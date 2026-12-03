# CLAUDE.md

## Projeto
App mobile para piscineiros registrarem a visita de manutenção de uma piscina em poucos toques e enviarem o relatório para o grupo de WhatsApp da empresa.

Fase atual: **Fase 1 — app sozinho, sem backend.** Especificação completa em `docs/SPEC-fase1.md`. Leia antes de implementar qualquer tela.

## Princípio número 1: menos toques
O usuário é o piscineiro, no sol, com a mão molhada, com pressa.
- Meta: visita normal registrada em **até 5 toques** e **menos de 30 segundos**.
- O relatório é sobre **produtos usados**, não sobre a rotina de limpeza. Não adicionar perguntas de limpeza (net, vacuum, brush).
- Tudo começa zerado ou fechado. O piscineiro só toca no que usou. Produtos condicionais (ácido, bicarbonato, shock) só aparecem quando a condição é marcada.
- Botões grandes (mínimo de 56 px de altura), alto contraste, legíveis no sol.
- Nada de digitação obrigatória. Texto só em Observações, e com opção de ditar por voz.
- Uma tela só, com rolagem. Sem assistente de várias etapas com "próximo".
- Antes de adicionar qualquer toque ou campo, pergunte se ele é realmente necessário.

## Stack
- Expo (React Native) + TypeScript, testável no Expo Go durante o desenvolvimento.
- `expo-camera` para a foto, `expo-location` para coordenadas e `reverseGeocodeAsync` (geocoder nativo, sem API paga).
- `react-native-view-shot` para gravar o carimbo (endereço, data, hora, coordenadas) na foto.
- Armazenamento local: `expo-sqlite` para o histórico de visitas.
- Compartilhamento: share sheet do sistema, com o WhatsApp como destino principal.

## Regras do projeto
- Produtos, tarefas e regras de dose vêm de `config/checklist.json`. Nunca deixar produto ou dose fixos no código.
- Todo produto tem `unidade`, `custo` e `preco` no JSON, mesmo que a fase 1 não use. A fase 3 (dashboard) vai calcular o custo por visita.
- O app precisa funcionar 100% offline. Sem sinal, nada pode travar ou se perder.
- O relatório é texto simples, **sem emojis**, curto, legível por qualquer pessoa do administrativo.
- Textos de interface em português (pt-BR). Os nomes dos produtos e unidades seguem o JSON (jug, yellow etc., como o piscineiro fala).
- Teste primeiro no Android, que é o principal aparelho dos piscineiros.
- Mudanças pequenas: uma funcionalidade por branch/PR.

## Fora do escopo da fase 1
Login, backend, sincronização, dashboard, cadastro de clientes, rotas e cobrança. Não implementar, mas não tomar decisões que impeçam isso depois. Por exemplo, cada visita tem um `id` UUID e um timestamp ISO, prontos para sincronizar na fase 2.
