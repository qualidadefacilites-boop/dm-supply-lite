# D&M Supply Lite

Gestão de suprimentos e expedição da central às lojas do Grupo D&M. Versão de homologação.

O arquivo `supply-src.tar.gz` reúne o código TypeScript, os recursos visuais, o OCR local e a estrutura do banco. A distribuição pública exclui credenciais, cadastros reais, históricos internos e bases de teste.

## Compilação

Em uma cópia limpa com Node 24, npm e tar disponíveis, execute `npm ci` e `npm run build`. A compilação extrai o pacote, verifica os tipos e gera `dist` para Cloudflare Pages. Para desenvolvimento use `npm run dev`. A extração substitui os arquivos das pastas empacotadas. Após editar os fontes extraídos, use `npx vite build` diretamente ou atualize o pacote antes de recompilar.

## Configuração

Use um projeto Supabase dedicado. Configure VITE_SUPABASE_URL e VITE_SUPABASE_PUBLISHABLE_KEY durante a compilação. No servidor configure SUPABASE_URL, SUPABASE_PUBLISHABLE_KEY, SUPABASE_SERVICE_ROLE_KEY e SUPPLY_ORIGIN. Guarde segredos apenas no servidor. Use compatibilidade nodejs_compat no Pages.

As migrações são para banco vazio e isolado. Não executar em banco compartilhado. O cadastro público deve permanecer fechado. Validar os perfis, os convites e a migração dos produtos antes de liberar a operação.
