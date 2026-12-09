# Prontuário pediátrico com IA na Microsoft Azure

**Estudo de caso.** Um webapp de consultório feito sob medida para uma pediatra. Ele calcula as curvas de crescimento automaticamente, organiza o prontuário e usa inteligência artificial para transcrever a consulta. Tudo roda 100% serverless na Azure, com os dados de saúde no Brasil.

> O código-fonte é privado (projeto de cliente). Este repositório mostra o problema, a solução, a arquitetura e as decisões técnicas. As telas são do **modo demonstração**, com marca neutra e pacientes fictícios.

![Painel do consultório](docs/img/01-painel.png)

---

## O problema

A pediatra registrava tudo em papel. A cada consulta, ela:

- **calculava a curva de crescimento à mão**: localizava peso, altura e perímetro cefálico nas tabelas da OMS e marcava o gráfico;
- procurava o histórico da criança em fichas e na Caderneta;
- reescrevia depois da consulta o que tinha conversado com os pais.

Ela queria **digitar os dados da criança e ter tudo pronto**, além de uma IA que **ouvisse a consulta e organizasse o que importa**, para ela só revisar e validar.

## A solução

| | |
|---|---|
| 📈 **Curvas automáticas** | Escore-Z, percentil e classificação em todos os indicadores, pelos padrões OMS 2006/2007 e INTERGROWTH-21st (prematuros, com idade corrigida). |
| 🎙️ **IA na consulta** | Transcreve a conversa em português e organiza queixa, exame físico, avaliação e conduta nos campos do prontuário. A médica revisa e aprova. |
| 📄 **Fim do papel** | Uma foto de ficha antiga, Caderneta ou laudo vira dados: a IA lê e a médica confere linha por linha antes de salvar. |
| 🗓️ **Rotina do consultório** | Agenda com lembrete por WhatsApp, vacinas do PNI 2026, marcos do desenvolvimento, exames com histórico, receitas e atestados. |
| 📡 **Monitoramento 24h** | Teste de disponibilidade a cada 15 minutos e alertas por e-mail quando o site cai ou a API falha: o suporte fica sabendo antes da clínica. |
| 🔐 **Segurança e LGPD** | Login com conta Microsoft (Entra ID), auditoria de cada acesso, versões dos registros, backup diário e dados em Brazil South. |

### Curvas de crescimento

As medições viram pontos nas curvas oficiais, com as faixas de ±2 e ±3 escores-Z. No exemplo abaixo, o IMC cai de canal: o sistema destaca a queda no painel antes da consulta.

![Curvas de crescimento](docs/img/02-curva.png)

### Resumo antes da consulta

O sistema calcula o que pede atenção e o que mudou desde a última visita. A IA pode transformar esse resumo em um parágrafo, mas os escores-Z **sempre vêm do motor de cálculo**, nunca do modelo.

![Resumo do paciente](docs/img/05-resumo.png)

### Agenda e lembrete por WhatsApp

A agenda tem visão por semana e dia, aviso de conflito e lembrete com mensagem pronta (modelo editável). O sistema avisa quando há horários de amanhã sem lembrete enviado.

![Agenda](docs/img/03-agenda.png)

### Vacinas

O Calendário Nacional de Vacinação 2026 (PNI) aparece por idade, com as doses atrasadas destacadas no painel.

![Vacinas](docs/img/04-vacinas.png)

### No celular

O sistema é uma PWA responsiva e pode ser instalado no celular como aplicativo.

<img src="docs/img/06-mobile.png" alt="Agenda no celular" width="320" />

---

## Arquitetura na Azure

![Arquitetura na Azure](docs/img/arquitetura.png)

```mermaid
flowchart LR
  MED[Pediatra / recepção<br/>computador, celular, PWA]

  subgraph AZ[Microsoft Azure]
    subgraph SWA[Azure Static Web Apps]
      AUTH[Autenticação<br/>Microsoft Entra ID]
      WEB[Frontend<br/>React + TypeScript]
      API[API serverless<br/>Azure Functions · Node.js]
    end
    subgraph ST[Azure Storage · Brazil South]
      TAB[(Table Storage)]
      BLOB[(Blob privado<br/>SAS temporária)]
    end
    subgraph AI[Azure AI Foundry]
      GPT[GPT-5.4 mini<br/>texto e visão]
      STT[gpt-4o-mini-transcribe]
    end
    subgraph MON[Azure Monitor · Brazil South]
      APPI[Application Insights]
      AV[Teste de disponibilidade]
      AL[Alertas por e-mail]
    end
  end

  ACT[GitHub Actions<br/>testes, deploy e backup]

  MED -- HTTPS + login --> AUTH --> WEB
  WEB -- /api --> API
  API --> TAB
  API --> BLOB
  API --> GPT
  API --> STT
  API -. telemetria .-> APPI --> AL
  AV -- /api/health --> API
  ACT --> SWA
```

| Recurso | Papel |
|---|---|
| **Azure Static Web Apps** | hospeda o site e a API; faz o login (Entra ID) e aplica papéis, CSP e cabeçalhos de segurança |
| **Azure Functions** | API REST: valida os dados, grava a auditoria e as versões, chama a IA e gera links SAS |
| **Azure Table Storage** | pacientes, medições, consultas, vacinas, exames, agenda, auditoria, versões e uso de IA |
| **Azure Blob Storage** | anexos em contêiner privado (acesso por SAS de poucos minutos) e backups |
| **Azure AI Foundry** | GPT-5.4 mini para texto e leitura de documentos; gpt-4o-mini-transcribe para a transcrição |
| **Application Insights + Log Analytics** | logs e falhas da API sem dados de pacientes, teste de disponibilidade e alertas por e-mail; tudo em Brazil South |
| **GitHub Actions** | testes e deploy a cada push; backup diário das tabelas |
| **Cost Management** | orçamento com alerta, além de um teto mensal de gasto com IA na própria API |

**Por que serverless:** um consultório tem uso concentrado em horário comercial. Sem servidor para manter, o custo acompanha o uso, e não há sistema operacional para atualizar.

---

## Decisões técnicas

**Motor de cálculo validado contra os dados oficiais**
- Escore-Z pelo método LMS, com as regras dos pacotes oficiais da OMS (`anthro` e `anthroplus`): ajuste além de ±3 DP, diferença de 0,7 cm entre comprimento e estatura e valores biologicamente implausíveis.
- Os testes conferem os resultados (±0,01) com o **conjunto de teste oficial da OMS, com mais de 2 mil medições**, e com as tabelas publicadas do INTERGROWTH-21st.

**IA como apoio, nunca como decisão** (Resolução CFM nº 2.454/2026)
- Toda saída da IA é um rascunho que a médica revisa antes de salvar.
- Antes do primeiro uso em cada paciente, o sistema registra que os responsáveis foram informados.
- Cada uso fica registrado no prontuário e na auditoria.
- Números clínicos (escores-Z, percentis, classificação) vêm do motor de cálculo, não do modelo.
- Orientações para os pais são geradas só a partir de trechos oficiais da Caderneta da Criança.

**Conteúdo clínico só de fontes oficiais**
- Calendário Nacional de Vacinação 2026 (PNI/Ministério da Saúde).
- Caderneta da Criança, 6ª edição (2024).
- Pontos de corte do SISVAN.

**Segurança e LGPD**
- Login obrigatório com conta Microsoft (Entra ID); o papel de acesso é conferido também na API.
- Trilha de auditoria imutável: quem viu, criou, alterou, excluiu, imprimiu ou usou IA.
- Versões anteriores de consultas, documentos e exames.
- Anexos em contêiner privado, acessados só por links temporários.
- Dados, backups e logs armazenados em Brazil South; backup diário; exportação completa do prontuário pelo próprio site.

**Observabilidade**
- Endpoint público `/api/health` que confere o Storage e não expõe nenhum dado nem detalhe de erro.
- Teste de disponibilidade a cada 15 minutos de 2 regiões, com alerta só quando a maioria das verificações falha (evita alarme falso).
- Alerta de erros na API, logs retidos por 30 dias, com teto diário de ingestão para o custo não surpreender.
- Custo do monitoramento: cerca de US$ 6 por mês.

**Qualidade**
- Mais de **80 testes automatizados**: motor de cálculo, regras clínicas, validação da API, auditoria, IA e agenda.
- Deploy contínuo: cada push roda os testes e só então publica.
- Modo demonstração com IndexedDB no navegador, para mostrar o sistema sem tocar em dados reais.

## Stack

`React 19` · `TypeScript` · `Vite` · `Vitest` · `Azure Static Web Apps` · `Azure Functions (Node.js)` · `Azure Table & Blob Storage` · `Azure AI Foundry (Azure OpenAI)` · `Microsoft Entra ID` · `GitHub Actions`

## Fontes

- OMS: *WHO Child Growth Standards* (2006) e *WHO Growth Reference 5–19 years* (2007).
- INTERGROWTH-21st: Villar J et al., *Lancet* 2014;384:857–868 e *Lancet Glob Health* 2015;3:e681–e691.
- Ministério da Saúde: Calendário Nacional de Vacinação 2026 e Caderneta da Criança, 6ª edição (2024).
- Conselho Federal de Medicina: Resolução nº 2.454/2026 (uso de IA na medicina).

---

**Desenvolvido por TEC.IN MSP.** Quer uma demonstração ou um projeto parecido para a sua clínica? Entre em contato pelo LinkedIn.

> Ferramenta de apoio à decisão clínica. Não substitui o julgamento do médico.
