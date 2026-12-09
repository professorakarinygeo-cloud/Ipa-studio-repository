# Piriquito Store 🐦

Loja demonstrativa de produtos físicos com modelo Piriquito selecionável.

- Itens sem estoque mostram **Não disponível**, com botão desativado.
- Painel local para testar mudança de estoque, sem backend compartilhado.
- Carteira de Bitcoin e Piriquito Credits zerada. Nenhuma mineração ou recompensa real está conectada.
- Carrinho demonstrativo sem checkout ou entrega.
- Site estático para GitHub Pages.

## Site
Settings > Pages > Deploy from a branch > main / (root).

## IPA
Actions > Gerar IPA nao assinado > Run workflow. Após a execução, baixe o artefato PiriquitoStore-unsigned-IPA. A compilação depende de runners macOS disponíveis e permissões de Actions. O IPA **não assinado não é instalável diretamente no iPhone**: Apple exige assinatura/provisionamento válidos. A versão iOS embute o site com WKWebView.

## Produção
Para vender itens físicos de verdade, integrar backend autenticado, catálogo e estoque real, fornecedores, cálculo de frete, pagamentos, antifraude, pedidos e atendimento. Para uso de Bitcoin real é necessária integração com sistema de pagamento e conciliação. Não divulgar a simulação como mineração verdadeira.