HTML


<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rosa Imperial - Joias Preciosas</title>
    <style>
        /* Estilos Gerais e Paleta Rosa */
        :root {
            --rosa-claro: #ffe4e1;
            --rosa-medio: #ffb6c1;
            --rosa-principal: #e68a9c;
            --rosa-escuro: #b35467;
            --texto-escuro: #4a2e35;
            --fundo-pagina: #fff9f9;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 0;
            background-color: var(--fundo-pagina);
            color: var(--texto-escuro);
        }

        /* Cabeçalho e Navegação */
        header {
            background-color: var(--rosa-principal);
            color: white;
            padding: 1.5rem;
            text-align: center;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }

        header h1 {
            margin: 0;
            font-size: 2.2rem;
            letter-spacing: 2px;
        }

        nav {
            background-color: var(--rosa-escuro);
            display: flex;
            justify-content: center;
            gap: 10px;
            padding: 10px 0;
        }

        nav button {
            background-color: transparent;
            color: white;
            border: 2px solid transparent;
            padding: 10px 20px;
            font-size: 1rem;
            font-weight: bold;
            cursor: pointer;
            border-radius: 20px;
            transition: all 0.3s ease;
        }

        nav button:hover, nav button.ativo {
            background-color: white;
            color: var(--rosa-escuro);
            border-color: white;
        }

        /* Conteúdo das Abas */
        main {
            max-width: 900px;
            margin: 30px auto;
            padding: 20px;
            background-color: white;
            border-radius: 12px;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.05);
            border: 1px solid var(--rosa-claro);
        }

        .aba-conteudo {
            display: none;
        }

        .aba-conteudo.ativa {
            display: block;
        }

        h2 {
            color: var(--rosa-escuro);
            border-bottom: 2px solid var(--rosa-medio);
            padding-bottom: 8px;
        }

        /* Cards e Grids de Produtos/Origem */
        .grid-cards {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-top: 20px;
        }

        .card {
            background-color: var(--fundo-pagina);
            border: 1px solid var(--rosa-medio);
            border-radius: 8px;
            padding: 15px;
            text-align: center;
        }

        .card h3 {
            color: var(--rosa-escuro);
        }

        .btn-comprar {
            background-color: var(--rosa-principal);
            color: white;
            border: none;
            padding: 8px 16px;
            border-radius: 5px;
            cursor: pointer;
            font-weight: bold;
        }

        .btn-comprar:hover {
            background-color: var(--rosa-escuro);
        }

        /* Rodapé */
        footer {
            text-align: center;
            padding: 20px;
            background-color: var(--rosa-claro);
            color: var(--texto-escuro);
            margin-top: 40px;
        }
    </style>
</head>
<body>

    <header>
        <h1>Rosa Imperial</h1>
        <p>A elegância das joias mais preciosas do mundo</p>
    </header>

    <nav>
        <button class="btn-aba ativo" onclick="abrirAba('inicio')">Início</button>
        <button class="btn-aba" onclick="abrirAba('joias')">Joias Preciosas</button>
        <button class="btn-aba" onclick="abrirAba('origem')">De Onde Vieram</button>
        <button class="btn-aba" onclick="abrirAba('comprar')">Como e Onde Comprar</button>
    </nav>

    <main>
        <section id="inicio" class="aba-conteudo ativa">
            <h2>Bem-vindo à Rosa Imperial</h2>
            <p>Descubra a fascinante história e a beleza incomparável das gemas e joias preciosas mais cobiçadas da história humana.</p>
            <p>Navegue pelas nossas abas para conhecer a origem das pedras, nosso catálogo exclusivo e as orientações para adquirir peças autênticas com total segurança.</p>
        </section>

        <section id="joias" class="aba-conteudo">
            <h2>Nossas Joias Preciosas</h2>
            <p>Conheça os quatro grandes pilares da alta joalheria mundial:</p>
            <div class="grid-cards">
                <div class="card">
                    <h3>Diamante Rosa</h3>
                    <p>Raríssimo e brilhante, simboliza sofisticação e amor eterno.</p>
                </div>
                <div class="card">
                    <h3>Rubi</h3>
                    <p>Uma pedra de cor vermelha intensa, conhecida por sua dureza e paixão.</p>
                </div>
                <div class="card">
                    <h3>Esmeralda</h3>
                    <p>Famosa por seu tom verde profundo e vibração exuberante.</p>
                </div>
                <div class="card">
                    <h3>Safira</h3>
                    <p>Tradicionalmente azul, mas encontrada em várias nuances elegantes.</p>
                </div>
            </div>
        </section>

        <section id="origem" class="aba-conteudo">
            <h2>A Origem das Pedras Preciosas</h2>
            <p>Cada gema conta uma história milenar gravada nas profundezas da Terra:</p>
            <ul>
                <li><strong>Diamante Rosa:</strong> Historicamente extraídos na famosa mina de Argyle, na Austrália, e em depósitos seculares na Índia.</li>
                <li><strong>Esmeralda:</strong> As minas mais famosas do mundo estão localizadas na Colômbia e no Brasil (Minas Gerais e Goiás).</li>
                <li><strong>Rubi:</strong> As melhores jazidas encontram-se em Mianmar (Birmânia), Moçambique e Sri Lanka.</li>
                <li><strong>Safira:</strong> Reconhecidas internacionalmente pelas jazidas da Caxemira, Madagascar e Sri Lanka.</li>
            </ul>
        </section>

        <section id="comprar" class="aba-conteudo">
            <h2>Como e Onde Comprar</h2>
            <h3>Onde Comprar</h3>
            <p>Você pode adquirir peças exclusivas diretamente em nossas boutiques físicas ou em nossa loja virtual oficial.</p>
            
            <h3>Guia de Compra</h3>
            <ol>
                <li><strong>Certificado de Autenticidade:</strong> Certifique-se de que a gema possui laudo emitido por laboratórios reconhecidos (ex: GIA).</li>
                <li><strong>Avalie os 4 Cs:</strong> Para diamantes e gemas, considere Corte, Cor, Clareza e Quilate (Carat).</li>
                <li><strong>Atendimento Personalizado:</strong> Entre em contato com nossos especialistas para encomendar peças sob medida.</li>
            </ol>
            <br>
            <button class="btn-comprar" onclick="alert('Redirecionando para o catálogo de vendas...')">Ir para o Catálogo de Compras</button>
        </section>
    </main>

    <footer>
        <p>&copy; 2026 Rosa Imperial Joias - Todos os direitos reservados.</p>
    </footer>

    <script>
        function abrirAba(nomeAba) {
            // Esconde todo o conteúdo das abas
            const conteudos = document.querySelectorAll('.aba-conteudo');
            conteudos.forEach(conteudo => conteudo.classList.remove('ativa'));

            // Remove a classe "ativo" de todos os botões
            const botoes = document.querySelectorAll('.btn-aba');
            botoes.forEach(botao => botao.classList.remove('ativo'));

            // Mostra a aba atual e ativa o botão correspondente
            document.getElementById(nomeAba).classList.add('ativa');
            event.currentTarget.classList.add('ativo');
        }
    </script>

</body>
</html>
