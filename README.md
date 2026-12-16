# Site Sambadeiras de Roda

Site institucional das Sambadeiras de Roda: plataforma de apresentação, memória e articulação cultural do coletivo.

🚧 **Status:** em planejamento. Versão atual da especificação: 0.1 (rascunho).

## Objetivo

Apoiar contratações, parcerias, inscrições em editais, divulgação de atividades públicas e a organização progressiva da memória do coletivo.

As Sambadeiras de Roda realizam apresentações de Samba de Roda e oficinas construídas de acordo com o contexto, o público e a proposta de cada atividade.

## Públicos prioritários

- Produtoras culturais, organizações parceiras e equipes responsáveis por inscrições em editais
- Empresas e organizações proponentes que desejem incluir o grupo em projetos
- Imprensa, pesquisadoras e pessoas interessadas na trajetória do coletivo
- Público geral interessado em acompanhar atividades e apresentações

## Escopo da primeira versão

| Página | Conteúdo |
|---|---|
| Início | Apresentação do coletivo e destaques principais |
| Quem somos | História, trajetória e propósito |
| Agenda pública | Próximas atividades abertas ao público |
| Memória | Galeria curada de fotos e vídeos autorizados |
| Contrate e Imprensa | Informações para produtoras, instituições e imprensa |
| Contato | E-mail, Instagram e, futuramente, WhatsApp institucional |

**Evoluções futuras:** páginas Sambadeiras (mini bios) e Projetos, quando houver conteúdo suficiente, e um acervo digital completo, com metadados, pesquisa e diferentes níveis de acesso.

## Diretrizes

- **Agenda:** exibe apenas atividades públicas futuras ou em andamento. Eventos privados, atividades internas e eventos encerrados não aparecem.
- **Memória:** a galeria é uma seleção curada e não substitui o acervo completo do grupo.
- **Atualização sem código:** o conteúdo é gerenciado por um painel de gestão, sob responsabilidade da gestora técnica do site e de uma pessoa da Comunicação.
- **Validação:** os grupos de trabalho validam os conteúdos ligados às suas atribuições.

## Cuidados com o conteúdo

- Conteúdos relacionados ao sagrado, aos fundamentos e a memórias sensíveis só são publicados após validação dos GTs responsáveis e, quando necessário, das lideranças.
- Toda foto e todo vídeo publicados respeitam créditos e autorizações de imagem.
- O acervo bruto e os termos de autorização **não** são armazenados neste repositório.

Regras completas: [Governança de conteúdo](docs/governanca-de-conteudo.md)

## Estrutura do repositório

```
├── docs/
│   ├── especificacao-mvp.md
│   ├── governanca-de-conteudo.md
│   ├── decisoes/            # arquitetura, painel de gestão e hospedagem
│   └── artefatos/
├── content/                 # conteúdo editado pelo painel de gestão
│   ├── paginas/
│   ├── agenda/              # um arquivo por atividade
│   └── memoria/
├── public/
│   ├── img/                 # apenas imagens selecionadas e autorizadas
│   └── docs/                # release para imprensa
└── src/                     # código do site
```

## Próximos passos

- [ ] Validar escopo, governança e limites de publicação com lideranças e GTs
- [ ] Selecionar e organizar os materiais disponíveis
- [ ] Definir arquitetura técnica, painel de gestão e hospedagem
- [ ] Desenvolver identidade visual digital e protótipo
- [ ] Construir, testar e publicar a primeira versão

## Documentação

- [Especificação do MVP](docs/especificacao-mvp.md)
- [Versão visual da especificação do MVP (v0.1)](docs/artefatos/especificacao-mvp-v0.1.pdf)
- [Governança de conteúdo](docs/governanca-de-conteudo.md)

## Créditos

Autoria técnica e metodológica: Baobá Inteligência.