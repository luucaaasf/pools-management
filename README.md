# pools-management

App mobile para piscineiros registrarem os produtos usados em cada visita (cloro, ácido, bicarbonato, shock), com foto carimbada com endereço, data e hora, e enviarem o relatório para o WhatsApp da empresa.

- Regras do projeto para o Claude Code: [`CLAUDE.md`](CLAUDE.md)
- Especificação da fase 1: [`docs/SPEC-fase1.md`](docs/SPEC-fase1.md)
- Produtos e regras: [`config/checklist.json`](config/checklist.json)

## Como continuar no Claude Code

1. Instale o Claude Code (Mac, Linux ou WSL):
   ```bash
   curl -fsSL https://claude.ai/install.sh | bash
   ```
   No Windows (PowerShell): `irm https://claude.ai/install.ps1 | iex`
2. Tenha o Node.js instalado (necessário para o Expo).
3. Clone e abra:
   ```bash
   git clone https://github.com/luucaaasf/pools-management
   cd pools-management
   claude
   ```
4. Primeiro pedido:
   > Leia o CLAUDE.md e o docs/SPEC-fase1.md. Faça a tarefa 1 da ordem de construção: crie o projeto Expo com TypeScript nesta pasta, carregue o config/checklist.json e mostre uma tela simples listando os produtos. Trabalhe numa branch nova e abra um PR no final.
5. Para testar no celular: `npx expo start` e leia o QR code com o app Expo Go.
