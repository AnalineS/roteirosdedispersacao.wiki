# Sistema de Personas

O sistema utiliza dois assistentes de IA com personalidades e propositos distintos para atender diferentes necessidades dos usuarios.

## Visao Geral

```
┌─────────────────────────────────────────────────────────────┐
│                    SELETOR DE PERSONA                        │
│         PersonaSelectorUnified.tsx (Homepage)                │
└─────────────────────────┬───────────────────────────────────┘
                          │
          ┌───────────────┴───────────────┐
          │                               │
┌─────────▼─────────┐         ┌───────────▼─────────┐
│   Dr. Gasnelio    │         │        Ga           │
│    (Tecnico)      │         │    (Empatico)       │
├───────────────────┤         ├─────────────────────┤
│ Llama 3.2-3B      │         │ Kimie K2 Chat       │
│ OpenRouter API    │         │ OpenRouter API      │
└─────────┬─────────┘         └─────────┬───────────┘
          │                             │
          └──────────────┬──────────────┘
                         │
              ┌──────────▼──────────┐
              │    Sistema RAG      │
              │  (Base Conhecimento)│
              └─────────────────────┘
```

## Dr. Gasnelio

### Perfil

| Atributo | Valor |
|----------|-------|
| Papel | Farmaceutico clinico especialista |
| Modelo | Meta Llama 3.2-3B |
| Estilo | Tecnico, cientifico, com citacoes |
| Publico | Profissionais de saude |

### Caracteristicas

- Respostas baseadas em evidencias
- Citacoes de literatura cientifica
- Terminologia tecnica precisa
- Validacao de dosagens e protocolos
- Referencias ao PCDT Hanseniase 2022

### Exemplo de Resposta

```
Usuario: Qual a dose de rifampicina para PB?

Dr. Gasnelio: De acordo com o PCDT Hanseniase 2022 do Ministerio
da Saude, para pacientes paucibacilares (PB), a rifampicina e
administrada na dose de 600mg (2 capsulas de 300mg), em dose
unica mensal supervisionada, durante 6 meses de tratamento.

Referencia: Brasil. Ministerio da Saude. Protocolo Clinico e
Diretrizes Terapeuticas da Hanseniase. Brasilia: MS, 2022.
```

## Ga

### Perfil

| Atributo | Valor |
|----------|-------|
| Papel | Assistente educadora empatica |
| Modelo | Kimie K2 Chat |
| Estilo | Acolhedor, simples, acessivel |
| Publico | Pacientes e familiares |

### Caracteristicas

- Linguagem simples e clara
- Traducao de termos tecnicos
- Suporte emocional
- Foco no entendimento do paciente
- Incentivo a adesao ao tratamento

### Exemplo de Resposta

```
Usuario: Tenho que tomar rifampicina, o que e isso?

Ga: A rifampicina e um dos remedios que vai te ajudar a ficar
curado(a) da hanseniase. Voce vai tomar ela uma vez por mes,
junto com o profissional de saude no posto. E normal a urina
ficar avermelhada depois de tomar - nao se preocupe, isso e
esperado e passa rapido. O importante e nao faltar nas consultas
mensais, combinado?
```

## Subpaginas

- [Dr. Gasnelio - Detalhes](Persona-Dr-Gasnelio)
- [Ga - Detalhes](Persona-Ga)
- [Integracao Frontend](Personas-Integracao-Frontend)
