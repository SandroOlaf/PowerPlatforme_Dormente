# PowerPlatforme Dormente

Documentação funcional e técnica para construir um aplicativo Power Platform de controle de dormentes e investimentos metálicos.

## Objetivo

O aplicativo controla autenticação por matrícula, permissões de administração, estoque atual por destino operacional, registros de chegada, registros de despacho/saída e últimas movimentações de dormentes e investimentos metálicos.

## Documentos

- [Especificação do app Power Platform](docs/especificacao-power-platform.md)
- [Referência Django para modelar o app](docs/referencia-django.md)

## Stack sugerida

- **Power Apps Canvas App** para a interface operacional.
- **SharePoint Lists** como fonte de dados inicial, modeladas com uma lógica parecida com `models.py` do Django.
- **Power Automate** para notificações, auditoria e aprovações futuras.
- **Microsoft 365 / Entra ID** para reforço de identidade quando o app evoluir para ambiente produtivo.
