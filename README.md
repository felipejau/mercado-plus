# Mercado+ 🛒
Calculadora de compras com leitor de código de barras. PWA em HTML, CSS e JavaScript puro, sem servidor.

## Recursos
- Total em tempo real, com quantidade por item
- Leitura de código de barras (EAN/UPC) pela câmera, com lanterna em aparelhos compatíveis
- Base de produtos que aprende novos códigos
- Importação de arquivo .txt em Backup e restauração (`nome - código de barras`, `nome [tab] código de barras`, texto da nota ou `código;nome;preço`)
- Perfis de compra separados
- Backup e restauração em JSON
- Instalável e com uso offline

## Como usar
1. Toque em **Escanear** e aponte para o código.
2. Produto novo: informe o nome (só na 1ª vez).
3. Digite o valor e a quantidade, depois **Adicionar e ler próximo**.

## Requisitos
- Câmera: HTTPS e navegador com `BarcodeDetector` (ex.: Chrome no Android).
- Sem esse suporte, a leitura de código não fica disponível.

## Privacidade
Os dados ficam no `localStorage` do navegador. Faça backup antes de limpar os dados do site.

## Publicar no GitHub Pages
```bash
git init
git add .
git commit -m "Mercado+ v1"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/mercado-plus.git
git push -u origin main
```
No GitHub: **Settings > Pages > Deploy from a branch > main / (root)**.
