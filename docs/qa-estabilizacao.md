# QA da estabilização — VerdeUrbano (Sprint 4)

Teste ponta a ponta feito em **01/12/2026** por Douglas Cruz de Araújo, seguindo o roteiro da
Fase 1 do [`roadmap.md`](roadmap.md). Complementa os testes automatizados.

## Como foi testado

- **App:** build web (`flutter build web --dart-define=EMULADOR=true`), num navegador com tela de
  celular (412 × 900) e localização simulada em Aracaju.
- **Banco:** Emulator Suite do Firebase (Auth + Firestore) com as regras de `firestore.rules`.
  Cada gravação foi conferida direto no banco, não só na tela.
- **Automação:** Playwright, clicando pela árvore de acessibilidade do Flutter (os mesmos rótulos
  que o TalkBack lê) e lendo o console do navegador.
- **Contas:** um admin e uma usuária comum ("Marina Alves", a persona prioritária).

| Verificação automática | Resultado |
|---|---|
| `flutter analyze` | 0 erros (2 avisos de API depreciada do `MaterialUiCompatibilityBridge`) |
| `flutter test` | 50 de 50 passando |
| `npm test` (regras do Firestore no emulador) | 39 de 39 passando |
| Console do navegador numa sessão nova | 0 erros |

## Resultado por item do roteiro

✅ passou · 🟡 passou em parte · ⬜ não testado aqui (precisa de celular ou emulador Android)

| Item | Resultado | Evidência |
|---|---|---|
| R1.1 Cadastro cria `usuarios/{uid}` com `papel = usuario` | ✅ | Documento conferido no Firestore |
| R1.2 Senha errada mostra mensagem em português | ✅ | "E-mail ou senha incorretos.", a mesma mensagem para e-mail inexistente (não revela quem tem conta) |
| R1.2 Sem internet | ⬜ | Testar no celular em modo avião |
| R1.3 Recuperar senha | ⬜ | Não testado |
| R1.4 Excluir conta anonimiza avaliações | ✅ | Conta saiu do Auth, perfil apagado, avaliação ficou como "Usuário removido" e a média do local se manteve |
| R1.5 Explorar sem conta | ✅ | Visitante vê Início, mapa e local. Ao tentar avaliar, vai ao login e, depois de criar a conta, volta direto para a avaliação |
| R1.6 Início com distância, nota, horário, selo Acessível; mais perto primeiro | ✅ | [print](qa/02-inicio.png) |
| R1.7 Busca ignora acento | ✅ | "inacio" acha "Inácio Barbosa". **Bug corrigido:** "porto dantas" não achava "Porto D'Antas" |
| R1.8 Filtros combinados e contador | ✅ | Caminhada → 5, + Rampas → 3, + 3 km → 2 locais |
| R1.9 Mapa com pinos, card e Minha localização | ✅ | **Bug corrigido:** o mapa abria em São Paulo, sem nenhum pino à vista. [print](qa/05-mapa.png) |
| R1.10 3 toques até o app de mapas | ✅ | Card → Rota → Iniciar navegação abre o Google Maps com o destino e o modo a pé. [print](qa/04-rota.png) |
| R1.11 Avaliar e editar mudam a média na hora | ✅ | Resumo do local atualizado na transação (nota 4 → 2 ao editar). Excluir avaliação não testado |
| R1.12 Avaliar de novo edita, não duplica | ✅ | Id da avaliação = uid do autor; uma avaliação por pessoa |
| R1.13 Foto pela galeria | 🟡 | Galeria ok. Uma imagem de 15 MB foi reduzida para ~680 KB e aceita (abaixo do limite de ~700 KB). Câmera só no celular |
| R1.14 Criar, editar, cancelar evento | ✅ | Cancelado continua visível com "(cancelado)". Excluir não testado; data no passado está coberta por teste automatizado |
| R1.15 Favoritar e ver em Salvos | ✅ | "Favoritos · 1" na aba Salvos |
| R1.16 Sinalizar; admin vê e resolve | ✅ | Validação exige descrição; admin vê local, data e motivo e marca como resolvida. [print](qa/06-admin.png) |
| R1.17 Sugerir local → pendente | 🟡 | Sugestão gravada como `pendente` e mostrada no perfil do autor como "Aguardando revisão". A publicação pelo admin não foi testada. **Bug corrigido:** o formulário deixava enviar com a Cidade vazia. [print](qa/07-validacao.png) |
| R1.18–R1.20 Offline e diário (SQLite) | ⬜ | O SQLite não roda na web. Testar no celular |
| R1.24 Fidelidade ao protótipo | 🟡 | Login, Início, Local, Rota e Mapa seguem o guia visual. Falta a comparação tela a tela com o PDF |

## Bugs encontrados e corrigidos

| # | Bug | Causa | Correção |
|---|---|---|---|
| 1 | Mapa abria em São Paulo, longe de todos os locais | O `IndexedStack` cria a aba Mapa na abertura do app, antes de chegarem a localização e os locais; `initialCenter` só vale no primeiro build e ficava no padrão | Padrão em Aracaju e recentralização única quando os dados chegam (`mapa_tela.dart`) |
| 2 | Locais de exemplo com cidade "São Paulo" | Sobra de antes da troca para os locais de Aracaju | `cidade: 'Aracaju'` (`dados_exemplo.dart`) |
| 3 | "porto dantas" não achava "Porto D'Antas" | A normalização da busca não tirava o apóstrofo | `normalizarTexto` ignora apóstrofos e espaços repetidos, com teste (`area_verde.dart`) |
| 4 | Sugestão enviada com a Cidade vazia | `Form` + `ListView`: os campos fora da tela saem da árvore e o `validate()` não os vê | `SingleChildScrollView` + `Column` (`area_form_tela.dart`) |
| 5 | "Cidade é obrigatório.", "Latitude inválido." | Mensagem genérica no masculino | "Preencha o campo Cidade.", "Valor inválido em Latitude." (`validadores.dart`) |

## Observações (sem correção nesta rodada)

- O texto do cartão de sinalização no painel do admin (local, data e motivo) não é lido pela
  acessibilidade, só os botões. Vale revisar com o TalkBack (R2.4).
- Na web, o tooltip das estrelas da avaliação aparece ao passar o mouse e cobre a linha de baixo.
  No celular não acontece, porque não existe hover.

## O que falta testar no celular

1. Diário: criar, editar e excluir, e conferir que continua lá depois de fechar o app (R1.20).
2. Baixar offline → modo avião → abrir pelo Salvos (R1.18) e a faixa "Sem internet" (R1.19).
3. Foto pela câmera (R1.13) e recuperação de senha (R1.3).
4. Fonte grande do Android (200%) e TalkBack (R2.4).
