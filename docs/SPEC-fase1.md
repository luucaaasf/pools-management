# Especificação — Fase 1

## Objetivo
O relatório final mostra à empresa **quais produtos foram usados em cada piscina, em que quantidade, onde e quando**, com a foto como prova. A limpeza (net, vacuum, brush) é rotina e não entra no app.

## Tela única: "Nova visita"
Uma tela com rolagem. Tudo começa zerado ou fechado, e o piscineiro só toca no que usou.

### 1. Local (automático)
- Endereço via GPS (reverse geocode), data e hora, preenchidos sozinhos.
- Um toque no endereço permite editar (o GPS às vezes erra o número).

### 2. Cloro
- Contador com botões – e +, de **0,5 em 0,5 jug**. Começa em 0.

### 3. pH
- Três botões: **Ok** (padrão) / **Alto** / **Baixo**.
- **Alto** → abre o contador de **Ácido** (para baixar o pH).
- **Baixo** → abre o contador de **Bicarbonato** (para subir a alcalinidade).
- **Ok** → nada a mais aparece.

### 4. Shock (piscina verde)
- Um botão liga/desliga: **"Shock (piscina verde)"**. Começa desligado.
- Ligado → abre dois contadores, **Yellow** e **Removedor de fosfato**. Ele preenche o que usou (um ou os dois).

### 5. Observações (opcional)
- Campo de texto com botão de microfone (ditado do teclado do sistema). Para problemas como bomba com barulho ou parada.

### 6. Foto e envio
- Botão grande "Tirar foto". A foto é tirada dentro do app e recebe o carimbo de endereço, data e hora.
- Botão "Enviar relatório" (habilitado só depois da foto). Abre o compartilhamento com a foto e o texto.
- A visita é salva localmente **antes** de abrir o compartilhamento.

### Contagem de toques (visita comum: só cloro)
+ cloro (1 ou 2) → foto (2) → enviar (1) → grupo no WhatsApp (1). **5 a 6 toques.**

## Relatório (texto, sem emojis)
```
Relatorio de visita
Endereco: 1234 NW 45th St, Coconut Creek, FL
Data: 03/12/2026 - 14:32
Piscineiro: Joao

Produtos utilizados:
- Cloro: 1,5 jug
- Acido: 1 jug (pH alto)
- Yellow: 2 (shock - piscina verde)

Observacoes:
Bomba fazendo barulho, verificar na proxima visita.
```
Regras: produto zerado não aparece. Sem produto nenhum → "Nenhum produto utilizado". Sem observações → a seção é omitida. O nome do piscineiro é configurado uma vez nas configurações do app.

## Configuração — `config/checklist.json`
Fonte de verdade dos produtos, unidades, passos e de qual condição abre qual produto. Mudar unidade ou adicionar produto = editar o JSON, sem mexer em código.

## Dados salvos por visita (preparando a fase 2)
`id` (UUID), `criadoEm` (ISO), `piscineiro`, `endereco`, `lat`, `lng`, `ph` (ok/alto/baixo), `shock` (true/false), `produtos[]` (id, quantidade, unidade), `observacoes`, `fotoUri`, `sincronizado` (false).

## Histórico
Lista das últimas visitas salvas no aparelho (data e endereço). Ao tocar numa visita, o app reenvia o relatório.

## Ordem de construção (uma tarefa por PR)
1. Projeto Expo + TypeScript + leitura do `checklist.json`
2. Foto com carimbo (câmera + GPS + reverse geocode + view-shot) — validar primeiro no Android
3. Tela única: cloro, pH e shock com os contadores
4. Observações com ditado
5. Texto do relatório + compartilhamento no WhatsApp
6. Salvar no SQLite + tela de histórico
7. Configurações (nome do piscineiro)
8. Teste em campo com o piscineiro

## Pontos técnicos de atenção
- Enviar imagem e texto juntos para o WhatsApp: o share padrão do Expo envia só o arquivo em alguns Androids. Se acontecer, usar `react-native-share` (exige development build, não roda no Expo Go) ou copiar o texto para a área de transferência e usar como legenda da foto.
- Comprimir a foto (por volta de 1600 px no lado maior, JPEG em torno de 70%).
- Sem permissão de localização, o app continua funcionando com o endereço digitado manualmente.

## Perguntas em aberto (confirmar com o piscineiro)
- Unidade e passo de ácido, bicarbonato, yellow e removedor de fosfato.
- Relatório em português ou em inglês?
