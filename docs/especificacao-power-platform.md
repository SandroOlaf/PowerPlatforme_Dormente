# Especificação do app Power Platform - Controle de Dormentes

## 1. Escopo do aplicativo

O app deve permitir que usuários autenticados por matrícula e senha registrem e consultem movimentações de dormentes e investimentos metálicos. A tela inicial deve consolidar estoque atual, atalhos operacionais, últimas movimentações e acessos administrativos para liberar ou bloquear usuários.

## 2. Premissas funcionais

- O app será construído como **Canvas App** no Power Apps.
- A organização funcional usará **Django como referência**: listas SharePoint equivalem a `models.py`, telas equivalem a `views.py`, formulários equivalem a `forms.py` e a administração do sistema equivale a um Django Admin simplificado.
- As bases serão criadas como **listas do SharePoint**.
- A autenticação solicitada será feita por matrícula e senha cadastradas em lista SharePoint.
- O controle de permissão será feito por perfil: `Administrador`, `Operador` e `Consulta`.
- Os destinos operacionais iniciais serão `TIOP` e `TECAF`.
- O estoque será calculado a partir das movimentações registradas, evitando manutenção manual de saldo.

> Observação de segurança: senha em lista SharePoint não é o modelo mais seguro para produção. Para um ambiente corporativo, a recomendação é usar login Microsoft 365/Entra ID e controlar autorização por grupos. Caso a lista de usuários seja mantida, use no mínimo uma coluna de senha temporária apenas para protótipo e restrinja fortemente permissões da lista.

## 3. Referência de arquitetura inspirada no Django

Para facilitar a construção, trate o app Power Platform como se fosse um projeto Django adaptado:

| Django | Power Platform neste app |
| --- | --- |
| `models.py` | Listas SharePoint `UsuariosApp`, `MovimentacoesDormentes` e `Avarias` |
| `forms.py` | Formulários de login, chegada, saída e avarias |
| `views.py` | Telas `scrLogin`, `scrInicio`, `scrRegistrarChegada`, `scrRegistrarSaida`, `scrAvarias` e `scrAdministracao` |
| `templates/` | Layout das telas, cards e galerias |
| `urls.py` | Navegação com `Navigate(...)` |
| Django Admin | Tela `scrAdministracao` |
| QuerySet/ORM | Fórmulas `LookUp`, `Filter`, `Sum`, `Patch` e `SortByColumns` |

A referência detalhada em pseudocódigo Django está no documento [Referência Django para modelar o app](referencia-django.md).

## 4. Listas SharePoint necessárias

### 4.1 Lista `UsuariosApp`

Armazena usuários autorizados a acessar o app.

| Coluna | Tipo | Obrigatória | Exemplo | Observação |
| --- | --- | --- | --- | --- |
| `Title` | Texto | Sim | João Silva | Nome do usuário |
| `Matricula` | Texto | Sim | 123456 | Deve ser única |
| `Senha` | Texto | Sim | 1234 | Usar apenas no protótipo |
| `Perfil` | Escolha | Sim | Administrador | Valores: Administrador, Operador, Consulta |
| `Ativo` | Sim/Não | Sim | Sim | Define se pode acessar |
| `Email` | Texto | Não | joao@empresa.com | Útil para notificações |
| `CriadoPorAdmin` | Texto | Não | 000001 | Matrícula do admin que liberou |

### 4.2 Lista `MovimentacoesDormentes`

Registra toda chegada e saída/despacho.

| Coluna | Tipo | Obrigatória | Exemplo | Observação |
| --- | --- | --- | --- | --- |
| `Title` | Texto | Sim | MOV-20260609-001 | Identificador da movimentação |
| `TipoMovimentacao` | Escolha | Sim | Chegada | Valores: Chegada, Saida |
| `Responsavel` | Texto | Sim | Maria Souza | Pessoa que registrou ou conduziu a movimentação |
| `MatriculaResponsavel` | Texto | Sim | 987654 | Matrícula do responsável logado |
| `DataMovimentacao` | Data e hora | Sim | 09/06/2026 10:30 | Data da chegada ou envio |
| `Destino` | Escolha | Sim | TIOP | Valores: TIOP, TECAF |
| `QuantidadeDormentes` | Número | Sim | 100 | Quantidade de dormentes |
| `QuantidadeInvestMetalico` | Número | Sim | 25 | Quantidade de investimentos metálicos |
| `Observacao` | Várias linhas de texto | Não | Entrega recebida | Observações livres |
| `Status` | Escolha | Sim | Registrado | Valores: Registrado, Cancelado |

### 4.3 Lista `Avarias`

Registra perdas, quebras ou inconsistências identificadas no estoque.

| Coluna | Tipo | Obrigatória | Exemplo | Observação |
| --- | --- | --- | --- | --- |
| `Title` | Texto | Sim | AV-20260609-001 | Identificador da avaria |
| `Destino` | Escolha | Sim | TIOP | Local onde a avaria ocorreu |
| `QuantidadeDormentes` | Número | Não | 3 | Dormentes avariados |
| `QuantidadeInvestMetalico` | Número | Não | 1 | Investimentos metálicos avariados |
| `Responsavel` | Texto | Sim | Carlos Lima | Quem registrou |
| `DataRegistro` | Data e hora | Sim | 09/06/2026 11:00 | Data do registro |
| `Descricao` | Várias linhas de texto | Sim | Peças danificadas | Detalhe da avaria |
| `Status` | Escolha | Sim | Aberta | Valores: Aberta, Resolvida, Cancelada |

## 5. Telas do Canvas App

### 5.1 Tela `scrLogin`

Campos e componentes:

- Entrada `txtMatricula` para matrícula.
- Entrada `txtSenha` com modo senha.
- Botão `btnEntrar`.
- Label de erro `lblErroLogin`.

Regra do botão Entrar:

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

### 5.2 Tela `scrInicio`

A tela inicial deve ser o painel principal do app.

Componentes recomendados:

- Card `Estoque TIOP - Dormentes`.
- Card `Estoque TIOP - Investimento metálico`.
- Card `Estoque TECAF - Dormentes`.
- Card `Estoque TECAF - Investimento metálico`.
- Card `Total enviado para TIOP`.
- Card `Total enviado para TECAF`.
- Botão `Registrar chegada`.
- Botão `Registrar saída/despacho`.
- Botão `Avarias`.
- Botão `Administrar sistema`, visível apenas para administradores.
- Galeria `Últimas movimentações`.

Fórmula para exibir estoque atual de dormentes no TIOP:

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

Fórmula equivalente para investimento metálico no TIOP:

```powerfx
Sum(
    Filter(MovimentacoesDormentes, Destino.Value = "TIOP" && TipoMovimentacao.Value = "Chegada" && Status.Value = "Registrado"),
    QuantidadeInvestMetalico
)
-
Sum(
    Filter(MovimentacoesDormentes, Destino.Value = "TIOP" && TipoMovimentacao.Value = "Saida" && Status.Value = "Registrado"),
    QuantidadeInvestMetalico
)
```

Para TECAF, trocar `"TIOP"` por `"TECAF"`.

Visibilidade do botão de administração:

```powerfx
varUsuarioLogado.Perfil.Value = "Administrador"
```

Itens da galeria de últimas movimentações:

```powerfx
FirstN(
    SortByColumns(
        Filter(MovimentacoesDormentes, Status.Value = "Registrado"),
        "DataMovimentacao",
        SortOrder.Descending
    ),
    10
)
```

### 5.3 Tela `scrRegistrarChegada`

Objetivo: registrar a entrada de dormentes e investimentos metálicos no estoque do destino escolhido.

Campos:

- `Responsavel` preenchido automaticamente pelo usuário logado.
- `DataMovimentacao`, com valor padrão `Now()`.
- `Destino`, com opções `TIOP` e `TECAF`.
- `QuantidadeDormentes`.
- `QuantidadeInvestMetalico`.
- `Observacao`.

Ação do botão `Salvar chegada`:

```powerfx
Patch(
    MovimentacoesDormentes,
    Defaults(MovimentacoesDormentes),
    {
        Title: "MOV-" & Text(Now(), "yyyymmddhhmmss"),
        TipoMovimentacao: {Value: "Chegada"},
        Responsavel: varUsuarioLogado.Title,
        MatriculaResponsavel: varUsuarioLogado.Matricula,
        DataMovimentacao: Now(),
        Destino: cmbDestino.Selected,
        QuantidadeDormentes: Value(txtQtdDormentes.Text),
        QuantidadeInvestMetalico: Value(txtQtdInvestMetalico.Text),
        Observacao: txtObservacao.Text,
        Status: {Value: "Registrado"}
    }
);
Notify("Chegada registrada com sucesso.", NotificationType.Success);
Navigate(scrInicio, ScreenTransition.Fade)
```

### 5.4 Tela `scrRegistrarSaida`

Objetivo: registrar o despacho ou envio para `TIOP` ou `TECAF`.

Campos:

- `Responsavel` preenchido automaticamente.
- `DataMovimentacao`, com valor padrão `Now()`.
- `Destino`, indicando para qual parte o material vai.
- `QuantidadeDormentes` enviados.
- `QuantidadeInvestMetalico` enviados.
- `Observacao`.

Antes de salvar, validar se há saldo suficiente. Exemplo para dormentes:

```powerfx
If(
    Value(txtQtdDormentesSaida.Text) > varSaldoDormentesDestino,
    Notify("Quantidade de dormentes maior que o saldo disponível.", NotificationType.Error),
    SubmitForm(frmSaida)
)
```

A saída deve ser registrada na mesma lista `MovimentacoesDormentes`, usando `TipoMovimentacao = Saida`.

### 5.5 Tela `scrAvarias`

Objetivo: registrar e consultar avarias.

Componentes:

- Formulário de cadastro de avaria.
- Galeria de avarias abertas.
- Filtro por destino e status.
- Botão para marcar como resolvida, disponível para administrador ou operador.

### 5.6 Tela `scrAdministracao`

Objetivo: liberar, bloquear ou alterar perfil de usuários.

Componentes:

- Galeria de usuários cadastrados.
- Formulário para novo usuário.
- Toggle `Ativo` para liberar ou bloquear acesso.
- Dropdown `Perfil` para definir permissões.

A tela inteira deve ter visibilidade controlada por:

```powerfx
varUsuarioLogado.Perfil.Value = "Administrador"
```

## 6. Regras de negócio

1. Apenas usuários ativos podem acessar o app.
2. Apenas administradores podem acessar a administração do sistema.
3. Operadores podem registrar chegada, saída e avarias.
4. Usuários de consulta podem visualizar estoque e movimentações, mas não podem registrar alterações.
5. Toda chegada aumenta o saldo do destino selecionado.
6. Toda saída diminui o saldo do destino selecionado.
7. Saídas não podem deixar o saldo negativo.
8. Movimentações canceladas não entram no cálculo de estoque.
9. A tela inicial deve mostrar TIOP e TECAF separadamente.
10. A galeria de últimas movimentações deve exibir data, tipo, destino, responsável, dormentes e investimentos metálicos.

## 7. Sugestão de navegação

```text
scrLogin
  -> scrInicio
       -> scrRegistrarChegada
       -> scrRegistrarSaida
       -> scrAvarias
       -> scrAdministracao
```

## 8. Indicadores da tela inicial

| Indicador | Cálculo |
| --- | --- |
| Dormentes no TIOP | Chegadas TIOP - Saídas TIOP |
| Investimento metálico no TIOP | Chegadas TIOP - Saídas TIOP |
| Dormentes no TECAF | Chegadas TECAF - Saídas TECAF |
| Investimento metálico no TECAF | Chegadas TECAF - Saídas TECAF |
| Enviados para TIOP | Soma de saídas com destino TIOP |
| Enviados para TECAF | Soma de saídas com destino TECAF |
| Últimas movimentações | Top 10 por data decrescente |

## 9. Próximas etapas de implementação

1. Validar a referência Django para confirmar modelos, telas, permissões e fluxo de navegação.
2. Criar as listas SharePoint conforme os esquemas acima, usando as classes Django de referência como guia.
3. Criar o Canvas App em branco no Power Apps.
4. Conectar o app às listas `UsuariosApp`, `MovimentacoesDormentes` e `Avarias`.
5. Criar a tela de login e testar autenticação por matrícula.
6. Criar a tela inicial com cards de estoque e últimas movimentações.
7. Criar os formulários de chegada, saída e avarias.
8. Criar a tela administrativa de usuários como equivalente simplificado do Django Admin.
9. Aplicar regras de visibilidade por perfil.
10. Testar cálculo de estoque para TIOP e TECAF.
11. Revisar segurança antes da publicação em produção.
