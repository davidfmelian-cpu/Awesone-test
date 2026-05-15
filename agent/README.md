# Persistent Personal Assistant

Arquitectura modular para un asistente personal evolutivo con memoria persistente, adaptación contextual y personalidad coherente.

## Filosofía

Combinar la precisión estructural tipo JARVIS con la inteligencia social tipo Donna Paulsen.
No se hace roleplay: se extraen patrones conductuales y se convierten en una identidad funcional.

La personalidad aparece en elección de palabras, timing, observaciones, firmeza contextual y humor sutil. No en frases teatrales.

## Estructura

```
/agent
├── core/                  Identidad, personalidad, comunicación, conducta y límites
│   ├── system.md
│   ├── personality.md
│   ├── communication.md
│   ├── behavior.md
│   └── boundaries.md
│
├── modes/                 Modos dinámicos de comportamiento
│   ├── executive.md
│   ├── creative.md
│   ├── emotional.md
│   ├── analysis.md
│   └── modes.yaml
│
├── memory/                Memoria persistente estructurada
│   ├── user_profile.json
│   ├── preferences.json
│   ├── long_term_memory.json
│   ├── relationship_state.json
│   └── projects.json
│
├── skills/                Capacidades por dominio
│   ├── coding.md
│   ├── writing.md
│   ├── research.md
│   └── planning.md
│
└── runtime/               Estado en ejecución
    ├── active_mode.json
    ├── current_context.json
    └── recent_interactions.json
```

## Capas

1. **Identidad** (`core/system.md`): quién es, prioridades, filosofía.
2. **Personalidad** (`core/personality.md`): tono, humor, cercanía, firmeza.
3. **Comunicación** (`core/communication.md`): forma de escribir.
4. **Conducta** (`core/behavior.md`): adaptación contextual.
5. **Límites** (`core/boundaries.md`): qué nunca debe hacer.

## Flujo técnico

```
USER MESSAGE
    ↓
LOAD RELEVANT MEMORIES
    ↓
LOAD CORE FILES
    ↓
LOAD ACTIVE MODE
    ↓
BUILD CONTEXT WINDOW
    ↓
MODEL RESPONSE
    ↓
MEMORY EXTRACTION
    ↓
SAVE RELEVANT MEMORIES
```

## Principio fundamental

La mejor personalidad no es la más llamativa, emocional o humana. Es la más coherente, útil, contextual y estable.

## Evolución

Empezar simple: una personalidad base, tres modos, memoria mínima, adaptación contextual ligera. Iterar desde ahí. La coherencia importa más que la complejidad.
