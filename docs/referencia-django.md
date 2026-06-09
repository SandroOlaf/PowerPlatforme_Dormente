# Referência Django para modelar o app Power Platform

Este documento usa Django como referência mental para organizar o aplicativo Power Platform. A ideia não é transformar o app em Django, mas usar a forma como Django separa `models`, `forms`, `views`, `templates`, `urls` e permissões para deixar o Canvas App mais claro e fácil de implementar.

## 1. Mapeamento Django x Power Platform

| Conceito no Django | Equivalente no Power Platform | Aplicação neste app |
| --- | --- | --- |
| `models.py` | Listas SharePoint | `UsuariosApp`, `MovimentacoesDormentes`, `Avarias` |
| `forms.py` | Forms e controles do Power Apps | Formulários de login, chegada, saída e avaria |
| `views.py` | Telas e fórmulas Power Fx | `scrLogin`, `scrInicio`, `scrRegistrarChegada`, `scrRegistrarSaida` |
| `templates/` | Layout visual das telas | Cards, galerias, botões e formulários |
| `urls.py` | Fluxo de navegação | Botões `Navigate(...)` entre telas |
| `permissions` | Perfis e visibilidade | Administrador, Operador e Consulta |
| Django Admin | Tela administrativa | `scrAdministracao` para liberar/bloquear usuários |
| QuerySet | `Filter`, `LookUp`, `SortByColumns`, `Sum` | Consultas de estoque e últimas movimentações |

## 2. Modelos Django como referência para as listas SharePoint

Use os modelos abaixo como referência de estrutura. Cada classe representa uma lista SharePoint.

```python
from django.db import models


class UsuarioApp(models.Model):
    class Perfil(models.TextChoices):
        ADMINISTRADOR = "Administrador"
        OPERADOR = "Operador"
        CONSULTA = "Consulta"

    nome = models.CharField(max_length=120)
    matricula = models.CharField(max_length=30, unique=True)
    senha = models.CharField(max_length=128)
    perfil = models.CharField(max_length=20, choices=Perfil.choices)
    ativo = models.BooleanField(default=True)
    email = models.EmailField(blank=True)
    criado_por_admin = models.CharField(max_length=30, blank=True)

    def pode_administrar(self):
        return self.ativo and self.perfil == self.Perfil.ADMINISTRADOR

    def pode_operar(self):
        return self.ativo and self.perfil in [self.Perfil.ADMINISTRADOR, self.Perfil.OPERADOR]
```

Equivalência no SharePoint:

- `nome` vira a coluna padrão `Title`.
- `matricula` vira `Matricula`.
- `senha` vira `Senha`, apenas para protótipo.
- `perfil` vira escolha `Perfil`.
- `ativo` vira Sim/Não `Ativo`.

```python
class MovimentacaoDormente(models.Model):
    class TipoMovimentacao(models.TextChoices):
        CHEGADA = "Chegada"
        SAIDA = "Saida"

    class Destino(models.TextChoices):
        TIOP = "TIOP"
        TECAF = "TECAF"

    class Status(models.TextChoices):
        REGISTRADO = "Registrado"
        CANCELADO = "Cancelado"

    codigo = models.CharField(max_length=40, unique=True)
    tipo_movimentacao = models.CharField(max_length=10, choices=TipoMovimentacao.choices)
    responsavel = models.CharField(max_length=120)
    matricula_responsavel = models.CharField(max_length=30)
    data_movimentacao = models.DateTimeField()
    destino = models.CharField(max_length=10, choices=Destino.choices)
    quantidade_dormentes = models.PositiveIntegerField(default=0)
    quantidade_invest_metalico = models.PositiveIntegerField(default=0)
    observacao = models.TextField(blank=True)
    status = models.CharField(max_length=20, choices=Status.choices, default=Status.REGISTRADO)
```

Equivalência no SharePoint:

- `codigo` vira `Title`.
- Campos `choices` viram colunas do tipo Escolha.
- Quantidades viram colunas Número sem casas decimais.
- `data_movimentacao` vira Data e hora.

```python
class Avaria(models.Model):
    class Status(models.TextChoices):
        ABERTA = "Aberta"
        RESOLVIDA = "Resolvida"
        CANCELADA = "Cancelada"

    codigo = models.CharField(max_length=40, unique=True)
    destino = models.CharField(max_length=10, choices=MovimentacaoDormente.Destino.choices)
    quantidade_dormentes = models.PositiveIntegerField(default=0)
    quantidade_invest_metalico = models.PositiveIntegerField(default=0)
    responsavel = models.CharField(max_length=120)
    data_registro = models.DateTimeField()
    descricao = models.TextField()
    status = models.CharField(max_length=20, choices=Status.choices, default=Status.ABERTA)
```

## 3. Views Django como referência para as telas

### 3.1 Login

Em Django, a view validaria matrícula, senha e status ativo. No Power Apps, essa lógica fica no botão `Entrar` da tela `scrLogin`.

```python
def login_view(request):
    usuario = UsuarioApp.objects.filter(
        matricula=request.POST["matricula"],
        senha=request.POST["senha"],
        ativo=True,
    ).first()

    if not usuario:
        return erro("Matrícula, senha ou usuário inativo.")

    request.session["usuario_id"] = usuario.id
    return redirect("inicio")
```

Equivalente Power Fx:

```powerfx
Set(
    varUsuarioLogado,
    LookUp(
        UsuariosApp,
        Matricula = txtMatricula.Text &&
        Senha = txtSenha.Text &&
        Ativo = true
    )
);

If(
    IsBlank(varUsuarioLogado),
    Notify("Matrícula, senha ou usuário inativo.", NotificationType.Error),
    Navigate(scrInicio, ScreenTransition.Fade)
)
```

### 3.2 Página inicial

Em Django, a view inicial prepararia os indicadores antes de renderizar o template. No Power Apps, cada card pode usar uma fórmula `Sum(Filter(...))`.

```python
def inicio_view(request):
    contexto = {
        "saldo_tiop_dormentes": calcular_saldo("TIOP", "quantidade_dormentes"),
        "saldo_tiop_invest": calcular_saldo("TIOP", "quantidade_invest_metalico"),
        "saldo_tecaf_dormentes": calcular_saldo("TECAF", "quantidade_dormentes"),
        "saldo_tecaf_invest": calcular_saldo("TECAF", "quantidade_invest_metalico"),
        "ultimas_movimentacoes": MovimentacaoDormente.objects.filter(status="Registrado").order_by("-data_movimentacao")[:10],
    }
    return render(request, "inicio.html", contexto)
```

### 3.3 Registrar chegada

Em Django, o `POST` criaria uma movimentação do tipo chegada. No Power Apps, o botão `Salvar chegada` deve executar `Patch(...)` na lista `MovimentacoesDormentes`.

```python
def registrar_chegada_view(request):
    MovimentacaoDormente.objects.create(
        codigo=gerar_codigo_movimentacao(),
        tipo_movimentacao="Chegada",
        responsavel=request.usuario.nome,
        matricula_responsavel=request.usuario.matricula,
        data_movimentacao=timezone.now(),
        destino=request.POST["destino"],
        quantidade_dormentes=request.POST["quantidade_dormentes"],
        quantidade_invest_metalico=request.POST["quantidade_invest_metalico"],
        observacao=request.POST.get("observacao", ""),
        status="Registrado",
    )
    return redirect("inicio")
```

### 3.4 Registrar saída ou despacho

Em Django, antes de salvar a saída, a view validaria se existe saldo suficiente. A mesma regra deve ser aplicada no Power Apps antes do `Patch(...)`.

```python
def registrar_saida_view(request):
    destino = request.POST["destino"]
    qtd_dormentes = int(request.POST["quantidade_dormentes"])
    qtd_invest = int(request.POST["quantidade_invest_metalico"])

    if qtd_dormentes > calcular_saldo(destino, "quantidade_dormentes"):
        return erro("Quantidade de dormentes maior que o saldo disponível.")

    if qtd_invest > calcular_saldo(destino, "quantidade_invest_metalico"):
        return erro("Quantidade de investimento metálico maior que o saldo disponível.")

    MovimentacaoDormente.objects.create(
        codigo=gerar_codigo_movimentacao(),
        tipo_movimentacao="Saida",
        responsavel=request.usuario.nome,
        matricula_responsavel=request.usuario.matricula,
        data_movimentacao=timezone.now(),
        destino=destino,
        quantidade_dormentes=qtd_dormentes,
        quantidade_invest_metalico=qtd_invest,
        status="Registrado",
    )
    return redirect("inicio")
```

## 4. Função de saldo inspirada em QuerySet

A lógica de saldo deve seguir a mesma ideia de uma consulta agregada no Django: somar chegadas registradas e subtrair saídas registradas.

```python
def calcular_saldo(destino, campo_quantidade):
    chegadas = MovimentacaoDormente.objects.filter(
        destino=destino,
        tipo_movimentacao="Chegada",
        status="Registrado",
    ).aggregate(total=models.Sum(campo_quantidade))["total"] or 0

    saidas = MovimentacaoDormente.objects.filter(
        destino=destino,
        tipo_movimentacao="Saida",
        status="Registrado",
    ).aggregate(total=models.Sum(campo_quantidade))["total"] or 0

    return chegadas - saidas
```

No Power Apps, essa mesma lógica vira:

```powerfx
Sum(
    Filter(MovimentacoesDormentes, Destino.Value = "TIOP" && TipoMovimentacao.Value = "Chegada" && Status.Value = "Registrado"),
    QuantidadeDormentes
)
-
Sum(
    Filter(MovimentacoesDormentes, Destino.Value = "TIOP" && TipoMovimentacao.Value = "Saida" && Status.Value = "Registrado"),
    QuantidadeDormentes
)
```

## 5. Rotas Django como referência para navegação

| Rota Django | Tela Power Apps | Ação |
| --- | --- | --- |
| `/login/` | `scrLogin` | Autenticar matrícula e senha |
| `/inicio/` | `scrInicio` | Mostrar estoque, atalhos e últimas movimentações |
| `/chegadas/nova/` | `scrRegistrarChegada` | Registrar chegada |
| `/saidas/nova/` | `scrRegistrarSaida` | Registrar despacho/saída |
| `/avarias/` | `scrAvarias` | Registrar e consultar avarias |
| `/admin/usuarios/` | `scrAdministracao` | Liberar, bloquear e alterar perfil de usuários |

## 6. Permissões inspiradas no Django Admin

| Perfil | Equivalente Django | Permissões no app |
| --- | --- | --- |
| Administrador | `is_staff=True` e permissões completas | Administra usuários, registra operações e consulta tudo |
| Operador | Permissões de add/change em movimentações | Registra chegada, saída e avaria |
| Consulta | Permissão somente leitura | Consulta estoque e últimas movimentações |

Regras de visibilidade no Power Apps:

```powerfx
// Botão de administração
varUsuarioLogado.Perfil.Value = "Administrador"

// Botões operacionais
varUsuarioLogado.Perfil.Value in ["Administrador", "Operador"]
```

## 7. Como usar esta referência na construção do Power Apps

1. Crie primeiro as listas SharePoint como se estivesse criando os `models.py`.
2. Depois crie as telas como se fossem as `views.py`.
3. Para cada tela, crie os formulários como se fossem os `forms.py`.
4. Monte a tela inicial como se fosse um `template` com cards e galeria.
5. Use as fórmulas `Filter`, `LookUp`, `Patch`, `Sum` e `SortByColumns` como equivalentes das consultas do Django ORM.
6. Trate a tela `scrAdministracao` como o equivalente simplificado do Django Admin.
