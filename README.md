# projeto<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Emagrecedor - Emagreça de Forma 100% Natural e Saudável</title>
    <style>
        :root {
            --primary-color: #2ecc71;
            --secondary-color: #3498db;
            --accent-color: #e74c3c;
            --light-color: #f9f9f9;
            --dark-color: #2c3e50;
            --text-color: #333;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: #f5fbf8;
            color: var(--text-color);
            line-height: 1.6;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        header {
            background: linear-gradient(135deg, var(--primary-color), #27ae60);
            color: white;
            padding: 40px 20px;
            text-align: center;
        }
        
        h1 {
            font-size: 2.8rem;
            margin-bottom: 15px;
        }
        
        h2 {
            font-size: 2rem;
            margin: 25px 0 15px;
            color: var(--dark-color);
        }
        
        h3 {
            font-size: 1.5rem;
            margin: 20px 0 10px;
            color: var(--dark-color);
        }
        
        p {
            margin-bottom: 15px;
            font-size: 1.1rem;
        }
        
        .cta-button {
            display: inline-block;
            background-color: var(--accent-color);
            color: white;
            padding: 18px 35px;
            font-size: 1.3rem;
            font-weight: bold;
            text-decoration: none;
            border-radius: 50px;
            margin: 25px 0;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
        }
        
        .cta-button:hover {
            background-color: #c0392b;
            transform: translateY(-3px);
            box-shadow: 0 6px 20px rgba(0, 0, 0, 0.25);
        }
        
        .section {
            padding: 50px 0;
            background-color: white;
            margin: 20px 0;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
        }
        
        .benefits {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 25px;
            margin: 30px 0;
        }
        
        .benefit-item {
            background-color: var(--light-color);
            padding: 25px;
            border-radius: 10px;
            border-left: 5px solid var(--primary-color);
        }
        
        .results {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            text-align: center;
            margin: 30px 0;
        }
        
        .result-item {
            padding: 20px;
            background: linear-gradient(135deg, #e8f5e9, #c8e6c9);
            border-radius: 10px;
        }
        
        .result-number {
            font-size: 2.5rem;
            font-weight: bold;
            color: var(--primary-color);
        }
        
        .testimonials {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 25px;
            margin: 30px 0;
        }
        
        .testimonial {
            background-color: var(--light-color);
            padding: 25px;
            border-radius: 10px;
            box-shadow: 0 3px 10px rgba(0, 0, 0, 0.08);
        }
        
        .testimonial-header {
            display: flex;
            align-items: center;
            margin-bottom: 15px;
        }
        
        .testimonial-avatar {
            width: 50px;
            height: 50px;
            background-color: #ddd;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            font-size: 1.5rem;
            margin-right: 15px;
            color: var(--dark-color);
        }
        
        .stars {
            color: #f1c40f;
            font-size: 1.2rem;
            margin: 10px 0;
        }
        
        .bonuses {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 25px;
            margin: 30px 0;
        }
        
        .bonus-item {
            background: linear-gradient(135deg, #e3f2fd, #bbdefb);
            padding: 25px;
            border-radius: 10px;
            text-align: center;
        }
        
        .bonus-icon {
            font-size: 3rem;
            margin-bottom: 15px;
        }
        
        .guarantee {
            text-align: center;
            background: linear-gradient(135deg, #fff3e0, #ffe0b2);
            padding: 40px;
            border-radius: 10px;
            margin: 30px 0;
        }
        
        .guarantee-number {
            font-size: 4rem;
            font-weight: bold;
            color: var(--accent-color);
            line-height: 1;
        }
        
        .faq-item {
            margin-bottom: 20px;
            border-bottom: 1px solid #eee;
            padding-bottom: 20px;
        }
        
        .offer {
            text-align: center;
            background: linear-gradient(135deg, #ffebee, #ffcdd2);
            padding: 40px;
            border-radius: 10px;
            margin: 30px 0;
        }
        
        .price {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 20px;
            margin: 20px 0;
        }
        
        .old-price {
            font-size: 1.8rem;
            text-decoration: line-through;
            color: #999;
        }
        
        .new-price {
            font-size: 2.8rem;
            font-weight: bold;
            color: var(--accent-color);
        }
        
        .features {
            text-align: left;
            max-width: 600px;
            margin: 0 auto;
        }
        
        .feature-item {
            display: flex;
            align-items: center;
            margin-bottom: 15px;
        }
        
        .checkmark {
            color: var(--primary-color);
            font-weight: bold;
            margin-right: 10px;
            font-size: 1.5rem;
        }
        
        footer {
            background-color: var(--dark-color);
            color: white;
            padding: 30px 0;
            text-align: center;
            margin-top: 50px;
        }
        
        .footer-links {
            margin-top: 15px;
        }
        
        .footer-links a {
            color: white;
            margin: 0 10px;
        }
        
        .center {
            text-align: center;
        }
        
        .highlight {
            color: var(--primary-color);
            font-weight: bold;
        }
        
        @media (max-width: 768px) {
            h1 {
                font-size: 2.2rem;
            }
            
            h2 {
                font-size: 1.8rem;
            }
            
            .cta-button {
                padding: 15px 30px;
                font-size: 1.1rem;
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="container">
            <h1>🌱 Emagreça de Forma 100% Natural e Saudável!</h1>
            <p>📘 Descubra o método simples, prático e eficaz para perder peso sem dietas malucas nem remédios prejudiciais.</p>
            <a href="https://pay.kiwify.com.br/4BdDzz4" class="cta-button">QUERO EMAGRECER AGORA!</a>
        </div>
    </header>
    
    <div class="container">
        <section class="section">
            <h2 class="center">✅ O Que Você Vai Aprender:</h2>
            <div class="benefits">
                <div class="benefit-item">
                    <h3>🍵 Receitas naturais</h3>
                    <p>Que aceleram o metabolismo em até 40%</p>
                </div>
                <div class="benefit-item">
                    <h3>⚡ Hábitos matinais</h3>
                    <p>Para ter mais energia o dia todo</p>
                </div>
                <div class="benefit-item">
                    <h3>🥗 Controle da fome emocional</h3>
                    <p>Sem sofrimento</p>
                </div>
                <div class="benefit-item">
                    <h3>🧘 Técnicas de relaxamento</h3>
                    <p>Para reduzir o cortisol (hormônio do estresse)</p>
                </div>
                <div class="benefit-item">
                    <h3>💧 Hidratação correta</h3>
                    <p>O segredo para eliminar toxinas</p>
                </div>
            </div>
            
            <div class="center">
                <a href="https://pay.kiwify.com.br/4BdDzz4" class="cta-button">QUERO RECEBER ESTES BENEFÍCIOS!</a>
            </div>
        </section>
        
        <section class="section">
            <h2 class="center">🔥 Por Que Este Método Funciona?</h2>
            <ul class="features">
                <li class="feature-item"><span class="checkmark">✔</span> Técnicas baseadas em estudos científicos da nutrição funcional</li>
                <li class="feature-item"><span class="checkmark">✔</span> Resultados sustentáveis, sem efeito sanfona</li>
                <li class="feature-item"><span class="checkmark">✔</span> Adaptável a qualquer rotina, mesmo para quem tem pouco tempo</li>
                <li class="feature-item"><span class="checkmark">✔</span> Não precisa cortar completamente seus alimentos favoritos</li>
                <li class="feature-item"><span class="checkmark">✔</span> Foco na saúde integral, não apenas no peso</li>
            </ul>
        </section>
        
        <section class="section">
            <h2 class="center">📈 Resultados Reais em Apenas 30 Dias</h2>
            <div class="results">
                <div class="result-item">
                    <div class="result-number">5-7kg</div>
                    <p>Perda de peso média</p>
                </div>
                <div class="result-item">
                    <div class="result-number">83%</div>
                    <p>Redução no desejo por doces</p>
                </div>
                <div class="result-item">
                    <div class="result-number">2x</div>
                    <p>Mais energia no dia a dia</p>
                </div>
            </div>
            
            <p class="center">✨ Mais de <span class="highlight">3.200 pessoas</span> já transformaram seus corpos e saúde com este método. Você pode ser o próximo caso de sucesso!</p>
            
            <div class="center">
                <a href="https://pay.kiwify.com.br/4BdDzz4" class="cta-button">QUERO MEU E-BOOK AGORA!</a>
            </div>
        </section>
        
        <section class="section">
            <h2 class="center">💬 O Que Nossos Leitores Dizem</h2>
            <div class="testimonials">
                <div class="testimonial">
                    <div class="testimonial-header">
                        <div class="testimonial-avatar">A</div>
                        <div>
                            <h3>Ana Clara, 32 anos</h3>
                            <div class="stars">★ ★ ★ ★ ★</div>
                        </div>
                    </div>
                    <p>"Perdi 7kg em apenas 5 semanas seguindo o método! O melhor é que não senti fome e nem precisei cortar completamente o que gosto. Aprendi a ter equilíbrio e hoje me sinto muito mais disposta!"</p>
                    <p><strong>Antes: 78kg | Depois: 71kg</strong></p>
                </div>
                
                <div class="testimonial">
                    <div class="testimonial-header">
                        <div class="testimonial-avatar">C</div>
                        <div>
                            <h3>Carlos, 41 anos</h3>
                            <div class="stars">★ ★ ★ ★ ★</div>
                        </div>
                    </div>
                    <p>"Sempre tentei dietas radicais e falhava. Com esse e-book aprendi a mudar meus hábitos de forma gradual. Em 2 meses perdi 9kg e o mais importante: mantive o peso por mais de 1 ano!"</p>
                    <p><strong>Antes: 92kg | Depois: 83kg</strong></p>
                </div>
                
                <div class="testimonial">
                    <div class="testimonial-header">
                        <div class="testimonial-avatar">M</div>
                        <div>
                            <h3>Mariana, 28 anos</h3>
                            <div class="stars">★ ★ ★ ★ ★</div>
                        </div>
                    </div>
                    <p>"Depois da gravidez estava com dificuldade para perder peso. As receitas e dicas do e-book me ajudaram a perder 6kg sem afetar minha amamentação. Meu marido também adotou os hábitos e já perdeu 5kg!"</p>
                    <p><strong>Antes: 68kg | Depois: 62kg</strong></p>
                </div>
                
                <div class="testimonial">
                    <div class="testimonial-header">
                        <div class="testimonial-avatar">R</div>
                        <div>
                            <h3>Roberto, 50 anos</h3>
                            <div class="stars">★ ★ ★ ★ ★</div>
                        </div>
                    </div>
                    <p>"Como médico, fiquei impressionado com a qualidade científica do conteúdo. Apliquei em mim mesmo e reduzi meu colesterol junto com 8kg em 2 meses. Agora recomendo para meus pacientes!"</p>
                    <p><strong>Antes: 86kg | Depois: 78kg</strong></p>
                </div>
                
                <div class="testimonial">
                    <div class="testimonial-header">
                        <div class="testimonial-avatar">J</div>
                        <div>
                            <h3>Juliana, 35 anos</h3>
                            <div class="stars">★ ★ ★ ★ ★</div>
                        </div>
                    </div>
                    <p>"O cardápio semanal do bônus foi o que salvou minha rotina! Não preciso mais pensar no que comer. Perdi 5kg no primeiro mês e continuo perdendo. Minha autoestima melhorou 100%!"</p>
                    <p><strong>Antes: 73kg | Depois: 68kg</strong></p>
                </div>
                
                <div class="testimonial">
                    <div class="testimonial-header">
                        <div class="testimonial-avatar">P</div>
                        <div>
                            <h3>Patrícia, 45 anos</h3>
                            <div class="stars">★ ★ ★ ★ ★</div>
                        </div>
                    </div>
                    <p>"Na menopausa estava quase desistindo de emagrecer. Esse método me mostrou que é possível! Perdi 4kg no primeiro mês e minha disposição voltou como há 10 anos atrás. Vale cada centavo!"</p>
                    <p><strong>Antes: 71kg | Depois: 67kg</strong></p>
                </div>
            </div>
            
            <div class="center">
                <a href="https://pay.kiwify.com.br/4BdDzz4" class="cta-button">QUERO TER RESULTADOS COMO ESTES!</a>
            </div>
        </section>
        
        <section class="section">
            <h2 class="center">🎁 Bônus Exclusivos</h2>
            <p class="center">(Disponíveis apenas durante esta oferta especial)</p>
            
            <div class="bonuses">
                <div class="bonus-item">
                    <div class="bonus-icon">📋</div>
                    <h3>Lista de Compras Inteligente</h3>
                    <p>✔ Alimentos que aceleram o metabolismo</p>
                    <p>✔ Onde comprar com melhor custo-benefício</p>
                    <p>✔ Versão vegetariana inclusa</p>
                </div>
                
                <div class="bonus-item">
                    <div class="bonus-icon">🍽️</div>
                    <h3>Cardápio Semanal Pronto</h3>
                    <p>✔ 4 semanas de refeições planejadas</p>
                    <p>✔ Opções rápidas para dias corridos</p>
                    <p>✔ Versão para famílias inclusa</p>
                </div>
                
                <div class="bonus-item">
                    <div class="bonus-icon">🎧</div>
                    <h3>Áudios de Meditação Guiada</h3>
                    <p>✔ Redução do estresse e ansiedade</p>
                    <p>✔ Controle da compulsão alimentar</p>
                    <p>✔ Melhora na qualidade do sono</p>
                </div>
            </div>
            
            <div class="center">
                <a href="https://pay.kiwify.com.br/4BdDzz4" class="cta-button">QUERO GARANTIR MEUS BÔNUS!</a>
            </div>
        </section>
        
        <section class="section">
            <div class="guarantee">
                <div class="guarantee-number">7</div>
                <h2>Garantia Incondicional de 7 Dias</h2>
                <p>Teste nosso método por 7 dias completos. Se por qualquer motivo você não estiver satisfeito, devolvemos 100% do seu dinheiro sem questionamentos. Sem letras miúdas, sem pegadinhas.</p>
                <p><strong>✔ Você não assume nenhum risco!</strong></p>
            </div>
        </section>
        
        <section class="section">
            <h2 class="center">❓ Perguntas Frequentes</h2>
            
            <div class="faq-item">
                <h3>1. Como receberei o e-book após a compra?</h3>
                <p>Imediatamente após a confirmação do pagamento, você receberá um e-mail com o link para download do e-book em PDF e todos os bônus. O processo é automático e você pode acessar o material em qualquer dispositivo.</p>
            </div>
            
            <div class="faq-item">
                <h3>2. Preciso seguir dietas restritivas com esse método?</h3>
                <p>Não! Nosso foco é na reeducação alimentar e em mudanças sustentáveis. Você aprenderá a fazer escolhas mais inteligentes sem precisar cortar completamente os alimentos que ama. O equilíbrio é a chave.</p>
            </div>
            
            <div class="faq-item">
                <h3>3. Quanto tempo leva para ver resultados?</h3>
                <p>A maioria dos nossos alunos começa a perceber diferenças já na primeira semana (mais energia, menos inchaço). A perda de peso significativa geralmente ocorre a partir da segunda/terceira semana, variando conforme o metabolismo de cada pessoa.</p>
            </div>
            
            <div class="faq-item">
                <h3>4. Posso usar o método se tiver problemas de saúde?</h3>
                <p>O método é 100% natural e baseado em alimentos, portanto seguro para a maioria das pessoas. Porém, se você tem condições específicas (diabetes, hipertensão, etc.), recomendamos consultar seu médico antes de iniciar qualquer mudança alimentar.</p>
            </div>
            
            <div class="faq-item">
                <h3>5. Como funciona a garantia de 7 dias?</h3>
                <p>Se dentro de 7 dias após a compra você achar que o conteúdo não atendeu suas expectativas, basta nos enviar um e-mail que devolveremos todo seu dinheiro, sem burocracia. Você nem precisa justificar sua decisão.</p>
            </div>
        </section>
        
        <section class="section">
            <div class="offer">
                <h2>⚠️ Oferta por Tempo Limitado!</h2>
                <p>Adquira agora e receba todos os bônus exclusivos</p>
                
                <div class="price">
                    <span class="old-price">R$ 97,00</span>
                    <span class="new-price">R$ 29,90</span>
                </div>
                
                <div class="features">
                    <div class="feature-item"><span class="checkmark">✔</span> E-book completo "Emagrecimento Natural" (PDF)</div>
                    <div class="feature-item"><span class="checkmark">✔</span> Lista de Compras Inteligente (bônus)</div>
                    <div class="feature-item"><span class="checkmark">✔</span> Cardápio Semanal Pronto (bônus)</div>
                    <div class="feature-item"><span class="checkmark">✔</span> Áudios de Meditação Guiada (bônus)</div>
                    <div class="feature-item"><span class="checkmark">✔</span> Acesso Imediato e Vitalício</div>
                    <div class="feature-item"><span class="checkmark">✔</span> Garantia de 7 Dias</div>
                </div>
                
                <a href="https://pay.kiwify.com.br/4BdDzz4" class="cta-button">SIM, QUERO EMAGRECER AGORA! 🚀</a>
                
                <p>Pagamento 100% seguro</p>
                <p>⏰ Essa oferta pode encerrar a qualquer momento. Não perca essa chance!</p>
            </div>
        </section>
    </div>
    
    <footer>
        <div class="container">
            <p>💚 Transforme seu corpo e sua saúde com métodos naturais. Sua nova vida começa agora!</p>
            <p>© 2023 Emagrecimento Natural. Todos os direitos reservados.</p>
            <p>Este produto não substitui o parecer médico profissional. Sempre consulte um médico antes de iniciar qualquer programa de emagrecimento.</p>
            <div class="footer-links">
                <a href="#">Termos de Uso</a> | <a href="#">Política de Privacidade</a>
            </div>
        </div>
    </footer>
</body>
</html>