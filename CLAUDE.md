# CLAUDE.md — Chá da Ana Helena (anahelenaabordo)

App pessoal de celular com as brincadeiras do Chá de Bebê da Ana Helena (13/12/2026), tema Ursinha Rosa. Mantido pela BK Serviços & Sistemas. **Não entra no BK Serviços HUB** (decisão do dono: é pessoal).

## Padrões
- Tudo em **português do Brasil**: interface, README, commits e comentários.
- Nada instalado no computador do usuário: GitHub Pages para hospedar, Supabase para o banco.
- **README sempre atualizado**: toda mudança no repositório entra no `README.md` no mesmo trabalho.
- **Nunca** guardar segredos no repositório nem na memória. As senhas dos papais existem só como hash bcrypt no banco. A chave `anon` no `index.html` é pública por natureza.
- Sem imagens novas, exceto a prévia do link (`previa.png`, 1200 × 630) e quando o usuário pedir.
- Por ser um app pessoal, **não** leva o link "BK Serviços ↗" na barra superior nem entra na rotina de divulgação da Área da Equipe; a prévia do WhatsApp fica fixa nas metatags do `index.html`.

## Arquitetura
- Um único `index.html` (telas: cadastro, Fortune Helena, lista de brincadeiras, Área dos Papais em `#papais`).
- Supabase: projeto **BK Serviços & Sistemas** (`nmrxdymgxqlgrgeizgso`). Tabelas `cha_*` no `public`, RLS ligada, sem acesso direto. As funções chamáveis `cha_*` (security definer) ficam no esquema **`equipe`**, o único exposto pela API deste projeto; o app manda `Content-Profile: equipe`. Função nova chamável pela API: criar em `equipe`, com `search_path = public`, e rodar `notify pgrst, 'reload schema'`. Detalhes no README.
- Admins: no máximo **papai e mamãe** (tabela `cha_admins`, `quem in ('papai','mamae')`), cada um com senha própria em bcrypt; só o papai cadastra a senha da mamãe. Na interface é sempre **"Área dos Papais"**, nunca "admin".
- Medidas guardadas em inteiros: altura em **mm**, peso em **g**. Ganha só quem acerta os dois exatos.

## Banco: cuidado com DELETE
- Migrações com `delete` dentro de funções podem ter a confirmação cancelada automaticamente pelo conector do Supabase. Prefira marcar registros como inativos (ex.: `cha_mm_duplas.ativa`, `cha_mm_rodadas.cancelada`, `cha_mm_jogo.geracao`).

## Nova brincadeira
1. Inserir a linha em `cha_brincadeiras` (`liberada = false`, `sempre = false`).
2. Criar a tela no `index.html` e ligar o clique em `#lista` (`data-b`).
3. Criar tabela/funções `cha_*` próprias, sem acesso direto às tabelas.
4. Atualizar o README.
