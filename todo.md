# Mounjaro Gelatina - TODO

## Migração do Site

- [x] Analisar e documentar estrutura do site original
- [x] Extrair e converter CSS do site original para Tailwind
- [x] Migrar imagens para CDN (manus-upload-file)
- [x] Implementar layout principal com quiz e seleção de tipo corporal
- [x] Implementar countdown timer de expiração da oferta
- [x] Implementar card de oferta principal com benefícios

## Integração de Pagamento Freepay

- [ ] Configurar variáveis de ambiente FREEPAY_PUBLIC_KEY e FREEPAY_SECRET_KEY (será feito no deploy na Vercel)
- [x] Integrar código create-pix.js como rota tRPC no backend
- [x] Implementar procedure tRPC para criar transação PIX
- [x] Implementar geração e exibição de QR Code PIX
- [x] Implementar validação de montante e dados do cliente

## Fluxo de Checkout

- [x] Criar componente de checkout com formulário de dados
- [x] Implementar chamada à API /api/create-pix
- [x] Exibir QR Code e código PIX para pagamento
- [x] Implementar tela de confirmação de pagamento
- [ ] Implementar status da transação e webhook de confirmação
- [x] Adicionar tratamento de erros e validações

## Funcionalidades do Site

- [ ] Implementar quiz de seleção de tipo corporal
- [ ] Implementar exibição de transformações por tipo corporal
- [ ] Implementar seção de depoimentos
- [ ] Implementar seção de garantia de reembolso
- [ ] Implementar seção de informações da nutricionista
- [ ] Implementar scroll suave para seção de oferta

## Testes e Validação

- [ ] Testar fluxo completo de quiz
- [ ] Testar integração com Freepay
- [ ] Testar geração de QR Code PIX
- [ ] Testar confirmação de pagamento
- [ ] Testar responsividade em diferentes dispositivos
- [ ] Testar tratamento de erros

## Deploy

- [ ] Criar checkpoint final
- [ ] Publicar site
