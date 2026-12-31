# Esmalteria Juliana Morim — Site Oficial (Arquivo Único)

Site institucional com simulador interativo de unhas em gel em tempo real, auditado para **SEO**, **acessibilidade (WCAG 2.1 AA)** e **performance**, mantendo toda a aplicação em um único arquivo `index.html`.

## Estrutura do Repositório

- `index.html` — Aplicação completa e autocontida (HTML semântico, CSS com tokens WCAG AA, 3 imagens otimizadas em base64 e JS modular via IIFE: `CONFIG`, `DATA`, `State`, `ColorUtils`, `NailRenderer`, `UI`, `Actions`, `App`).
- `robots.txt` — Instruções de indexação para buscadores (Google/Bing).
- `sitemap.xml` — Mapa do site para envio no Google Search Console.
- `CNAME.example` — Exemplo de configuração de domínio próprio para GitHub Pages (renomeie para `CNAME` ao ativar seu domínio).

## Publicação no GitHub Pages (passo a passo)

1. Crie um repositório público no GitHub (ex.: `esmalteria-juliana-morim`).
2. Faça upload dos arquivos deste pacote na raiz do branch `main`.
3. Vá em **Settings → Pages → Build and deployment**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` / `/ (root)`
   - Clique em **Save**.
4. Em poucos minutos o site estará no ar em `https://SEU-USUARIO.github.io/esmalteria-juliana-morim/`.

## Antes de Lançar para a Cliente (Checklist)

- [ ] **Substituir a URL placeholder** (`https://esmalteriajulianamorim.com.br/`) em `index.html` (`canonical`, `og:url` e JSON-LD), `robots.txt` e `sitemap.xml` pela URL final (GitHub Pages ou domínio próprio).
- [ ] **Substituir as 3 fotos ilustrativas** pelas fotos reais do estúdio e dos trabalhos da Esmalteria Juliana Morim.
- [ ] **Domínio próprio (opcional):** no Registro.br, aponte os registros DNS para o GitHub Pages, renomeie `CNAME.example` para `CNAME` e ative **Enforce HTTPS**.
- [ ] **Google Search Console:** cadastre a propriedade e envie o arquivo `sitemap.xml`.
- [ ] **Horários e valores:** mantenha "sob consulta no WhatsApp" ou preencha apenas valores/horários confirmados diretamente pela cliente.

## Nota de Performance (Opcional para Produção)

Por ser arquivo único sem etapa de build, o site usa Tailwind CSS Play CDN (`3.4.17`). Para máxima pontuação em Core Web Vitals no futuro, vale compilar o CSS com Tailwind CLI e trocar o `<script src="https://cdn.tailwindcss.com/...">` por CSS minificado embutido.
