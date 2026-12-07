Lz-store
Loja online — projeto final, com vitrine em HTML/CSS/JavaScript e chatbot de atendimento em Python/Flask.
O que é
Uma loja com páginas de categorias (moda, beleza, casa, cozinha, eletrodomésticos e esporte), mais vendidos, carrinho, login/cadastro e devolução de pedido, além de páginas de produto.
O chatbot atende o cliente em uma interface e o atendente em outra, com mensagens em tempo real entre as duas telas.
Como funciona o chatbot
Chatbot/app.py — aplicação Flask com as rotas:
/ — interface do cliente
/atendente — interface do atendente
/mensagens — lista as mensagens (GET, JSON)
/enviar_cliente e /enviar_atendente — envio de mensagens (POST)
O bot responde por menu:
1 — verificar pedido (ex.: 1001, 1002 ou 1003, com pedidos fictícios)
2 — central de ajuda
3 — falar com atendente, com encaminhamento para atendimento humano
As mensagens ficam em memória, sem banco de dados. Ao reiniciar o servidor, o histórico é perdido.
Tecnologias
HTML, CSS, JavaScript e Bootstrap — vitrine da loja
Python e Flask — chatbot e atendimento em tempo real
Como rodar
Loja (estática)
Abra FinalProject/trabalho_facul/Paginas/pagina-inicial/index.html no navegador, ou sirva a pasta com um servidor local.
Chatbot
cd Chatbot
pip install flask
python app.py
Depois abra http://127.0.0.1:5000/ para o cliente e http://127.0.0.1:5000/atendente para o atendente.
Estrutura
Lz-store/
├── Chatbot/
│   ├── app.py
│   └── templates/
│       ├── cliente.html
│       └── atendente.html
├── FinalProject/
│   ├── teste/                # versão de testes da vitrine
│   └── trabalho_facul/       # vitrine principal: páginas, produtos e imagens
└── bootstrap/                # arquivos do Bootstrap
Status
Projeto acadêmico finalizado. Melhorias possíveis: persistir as mensagens em banco de dados, ligar o chatbot ao catálogo real da loja e trocar o número de WhatsApp de exemplo por um número real.
