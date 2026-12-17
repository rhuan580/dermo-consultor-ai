O arquivo `prompts/master_agent.md` já é **autossuficiente** e contém o orquestrador + as regras dos três módulos:
1. Acesse a criação de **Gems** no painel do Gemini.
2. Copie todo o conteúdo de [`prompts/master_agent.md`](prompts/master_agent.md).
3. Cole na caixa de **Instruções do Sistema**.
4. Salve e comece a interagir escolhendo `[1] Mentor Técnico`, `[2] Recrutador` ou `[3] Treinador de Apresentação`.
### Opção 2: Gems Especializados ou Orquestração Modular (API)
Se você quiser criar um Gem dedicado para cada especialidade ou integrar em uma arquitetura multiagente via API, utilize os prompts individuais:
* [`prompts/subagent_knowledge_base.md`](prompts/subagent_knowledge_base.md)
* [`prompts/subagent_interview.md`](prompts/subagent_interview.md)
* [`prompts/subagent_pitch.md`](prompts/subagent_pitch.md)
---
## 📁 Estrutura do Repositório
```text
dermo-consultor-ai/
├── README.md
├── prompts/
│   ├── master_agent.md              # Orquestrador completo (pronto para Gemini Gems)
│   ├── subagent_knowledge_base.md   # Módulo 1: Mentor Técnico
│   ├── subagent_interview.md        # Módulo 2: Recrutador & Simulador de Balcão
│   └── subagent_pitch.md            # Módulo 3: Treinador de Apresentação (Pitch)
└── examples/
    ├── simulacao_mentor_tecnico.md  # Exemplo de uso do Módulo 1
    ├── simulacao_entrevista.md      # Exemplo de uso do Módulo 2 (Matriz SWOT)
    └── simulacao_pitch.md           # Exemplo de uso do Módulo 3 (Nota + Reescrita)
```
---
## ⚖️ Limites Éticos e Escopo Profissional
Todos os prompts do projeto seguem diretrizes estritas de segurança na dermoconsultoria:
* **Não substitui consulta médica:** o sistema não realiza diagnósticos clínicos nem recomenda medicamentos de prescrição médica (como ácido retinoico/tretinoína, isotretinoína, corticoides ou antibióticos).
* **Foco em prevenção:** reforço contínuo à fotoproteção diária de amplo espectro no uso de ácidos, despigmentantes e retinoides.
