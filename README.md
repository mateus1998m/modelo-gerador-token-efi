
<img width="1292" height="883" alt="image" src="https://github.com/user-attachments/assets/326264cd-68c5-4a6c-a8a6-4e318cb99cd2" />
Gerador de Token de Pagamento EfiPay

Este projeto fornece um formulário moderno de cartão de crédito integrado com a API da EfiPay para gerar tokens de pagamento de forma segura. Ele utiliza Vue.js para criar um visual interativo e reativo, permitindo que o usuário veja o cartão em tempo real enquanto preenche os dados.

Funcionalidades

Formulário de cartão com visualização dinâmica do cartão (frente e verso).

Máscara automática para número do cartão e CPF do titular.

Suporte a diferentes bandeiras de cartão (Visa, Mastercard, Amex, Elo, Hipercard, Discover).

Geração de Payment Token usando a biblioteca oficial da EfiPay.

Feedback visual de erros e alertas.

Compatível com ambientes Sandbox e Produção.

Configuração

Insira o seu Account ID da EfiPay no campo correspondente.

Selecione o ambiente desejado: sandbox ou production.

Preencha os dados do cartão e CPF do titular.

Clique em Gerar Token de Pagamento.

⚠️ Lembre-se de usar o ambiente correto para testes ou produção. Tokens gerados em Sandbox não podem ser usados em transações reais.

Como Usar

Clone ou baixe o projeto.

Abra o arquivo index.html em um navegador moderno.

Preencha os campos do cartão.

Clique no botão para gerar o token.

O token será exibido na seção de resultado, junto com a máscara do cartão.

Dependências

Vue.js 2

v-mask
 para máscaras de input

EfiPay Payment Token JS

Observações

Certifique-se que o script da EfiPay não esteja bloqueado por extensões ou navegador.

O mês de validade deve ser fornecido como string no formato MM.

Sempre valide os dados antes de gerar o token.
