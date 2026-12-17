<p align="center">
  <img src="assets/logo_atena.png" alt="Logo A.T.E.N.A." width="160">
</p>

<h1 align="center">A.T.E.N.A.</h1>
<p align="center"><i>Gêmeo digital cognitivo para equipamentos industriais</i></p>

<p align="center">
  <b>TCC apresentado em 01/12/2026: nota máxima, sem nenhuma correção.</b>
</p>

<p align="center">
  <img src="assets/tela_principal.png" alt="Tela principal da ATENA, com o cilindro em 3D e o chat (dados fictícios)" width="820">
</p>

---

## O que é

A ATENA é um sistema ciberfísico que dá "voz" a um equipamento industrial: ela lê a
telemetria em tempo real (MQTT, Modbus TCP ou OPC-UA), mostra um viewer 3D do equipamento e
conversa com o operador — por texto ou por voz, respondendo ao nome "ATENA" — usando
um modelo de linguagem escolhido pelo usuário (Google Gemini ou compatível com a OpenAI) que entende o contexto do equipamento e pode, com a
confirmação do operador, acionar comandos reais.

Projeto desenvolvido inicialmente como TCC em Engenharia de Controle e Automação, mas agora pensado como produto. A ideia é que sirva qualquer equipamento com sensores/atuadores MQTT, Modbus
TCP ou OPC-UA — basta trocar o projeto configurado.

## Destaques

- **MQTT, Modbus TCP e OPC-UA** — fala com o equipamento por qualquer um dos três
  protocolos, escolhido por projeto, sem precisar de gateway/bridge no meio. O OPC-UA
  tem modos seguros (assinatura e criptografia, com certificados).
- **Robôs industriais (em desenvolvimento)** — o robô é montado no editor 3D, a ATENA
  espelha as juntas ao vivo e leva o robô a posições salvas, sempre com confirmação.
- **Assistente de voz com wake word** — "ATENA" ativa a escuta, resposta com voz neural.
- **A IA é a do usuário** — cada um usa o seu modelo e a sua chave, ou roda sem IA.
- **Ações reais só com confirmação** — a IA pode propor um comando, mas nada é
  publicado no equipamento sem o operador confirmar explicitamente.
- **Alertas proativos** — a ATENA percebe sozinha quando um sensor sai da faixa
  configurada e avisa, sem precisar ser perguntada.
- **Gêmeo físico e diagnóstico** — compara o movimento real do atuador com o previsto
  por uma equação de movimento e avisa sobre desvios (desgaste, vazamento, atrito),
  com base de causas prováveis e prognóstico de quando um sinal cruzará o limite.
- **Validado em CLP real** — testado de ponta a ponta com um CLP Altus Nexto Xpress
  XP340 via MQTT com TLS 1.2.
- **Viewer 3D** do equipamento, com múltiplos objetos e ferramentas de manipulação.
- **Interface de programa de engenharia** — faixa de ferramentas, árvore do modelo,
  cubo de vista e quatro temas; tem instalador para Windows.
- **Configurável por projeto** — tópicos MQTT, comandos e modelos 3D não são fixos no
  código.

## Sobre este repositório

Este repo existe só para acompanhar o **progresso** do projeto — changelog, decisões
de design e (conforme forem ficando prontas) capturas de tela e vídeos.

O código-fonte é privado (é um projeto pessoal, que nasceu como TCC). Se você
tem interesse em ver o código, saber mais ou trocar uma ideia, me chama:

- LinkedIn: [André Cossa](https://linkedin.com/in/andré-cossa-06830b324)
- Email: andre.cossa@outlook.com.br
- Portfólio: [andrecossa-eng.github.io](https://andrecossa-eng.github.io)

## Acompanhe o progresso

Veja o [CHANGELOG.md](CHANGELOG.md) para o histórico de atualizações.
