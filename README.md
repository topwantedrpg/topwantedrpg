# TOP WANTED — NÃO-RP

Portal oficial para jogadores: https://topwantedrpg.github.io/topwantedrpg/

## Escopo vigente — 09/12/2026
O portal deve apresentar exclusivamente informações úteis ao jogador. A documentação técnica, o planejamento, a homologação e a administração não pertencem às páginas públicas do jogo.

### Navegação
- Como jogar: instruções de instalação, conexão e FAQ de 19 perguntas, com requisitos e respostas recolhidos por padrão.
- O jogo: identidade NÃO-RP, experiência solo, PvP/PvE, eventos e progressão.
- Mecânicas: câmera interna, direção por teclado, câmbio manual, dano e potência, capotamento, impactos e polícia NPC; apresentação da experiência proposta, sem declarar melhorias não homologadas como implementadas.
- Veículos: aquisição, exclusividade global, dinheiro virtual e preservação do patrimônio.
- Controles: atalhos essenciais de jogador; configurações podem variar.

### Regras de apresentação
Manrope, vermelho e azul, botões sólidos e degradês apenas em linhas decorativas. Download azul e conexão vermelha. Apenas um botão de download visível por página: no passo de instalação em Como jogar e no cabeçalho das demais páginas. Sempre tentar o link https://cfx.re/join/7b3veba primeiro; somente se falhar, abrir BROWSE SERVER e digitar exatamente `>179.0.177.146:30120`, sem `connect`.

### Manutenção e verificação
Fonte GitHub Pages: `main` / raiz. O HTML estático contém cinco páginas navegáveis por hash, sem dependência do servidor de jogo. A página exclusiva de mecânicas usa `#mecanicas`. Os links antigos para abas técnicas retornam à página de acesso. Não publicar segredos, registros privados, dados de jogadores nem detalhes técnicos operacionais. Não afirmar que funcionalidades estão disponíveis ao vivo sem verificação.

Implementação: commit `82d62a08c5a49bb40beaae264a297896c51f6616`. Verificação de código: cinco páginas, 15 dropdowns do FAQ, requisitos recolhidos, ordem de conexão preservada e painéis técnicos removidos do HTML. Publicação e renderização precisam de verificação separada.

### Histórico
O portal técnico anterior e todas as decisões documentadas estão preservados no histórico Git, incluindo o commit do HTML anterior `68b6aa32111b0db7fc0fc64574159b564cc00abc` e a [documentação anterior](https://github.com/topwantedrpg/topwantedrpg/blob/7bd515fa4a85a0dee1a89fa6577224282e4027f9/README.md). Não republicar o conteúdo técnico no site. A documentação interna e o código de gameplay permanecem no repositório privado topwantedrpg/topwanted.


### Identidade do sistema Top Wanted — 09/12/2026
Definição expressa pelo responsável: ranking de fugas contra a polícia NPC, realista e severa. Quanto maior a habilidade de escapar, melhor a posição no ranking. A apresentação pública destaca essa identidade na página inicial, na aba O jogo, nas mecânicas de polícia e no FAQ (16 perguntas). Não foram definidos novos critérios de pontuação, fórmula ou regras de desempate; esta atualização é de comunicação, não comprova o funcionamento ao vivo do ranking. Commit HTML: `b8a46b8559330c1e9d487b3dd2203e386bb7d8bd`.


### Simplificação de botões — 09/12/2026
Reduzidos de nove para dois links de download no HTML, com somente um visível por página. Removidas as repetições de download no FAQ, rodapé e CTAs inferiores; removido o bloco intermediário redundante de conexão. A conexão permanece disponível no cabeçalho, no passo principal e no CTA final de cada página. Commit HTML: `cc7038f5f2befc796ab4296a73ff88fab3638a87`.


### Localização, desempenho e periféricos — 09/12/2026
Informações públicas fornecidas pelo responsável: servidor brasileiro, em português (PT-BR), com ping brasileiro. Otimização voltada a uma experiência mais leve que GTA Online; não há benchmark comparativo verificado nem garantia de FPS ou latência. Compatibilidade com gamepads e volantes ainda em desenvolvimento; teclado e mouse recomendados. Destaques na página inicial, O jogo, Controles e FAQ (19 perguntas). Commit HTML: `a56c89834d4dd8902072ace05b56208f74e75247`.

### Polícia original do GTA 5 Online — 10/12/2026 (decisão vigente)
Por determinação do responsável, a polícia NPC deve ser 100% original do GTA 5 Online, com dificuldade nativa, sem aumento ou redução artificial. Esta diretriz substitui a descrição pública anterior de polícia aprimorada, realista e severa. Preservam-se o ranking de fugas e as regras próprias das missões. O portal foi corrigido na página inicial, no FAQ, em O jogo e em Mecânicas. Alteração exclusivamente editorial; não comprova homologação integral do comportamento policial no servidor. Commit HTML: `74b5ca544ee846c02f771f5abff7ae869a9dbaa5`.
