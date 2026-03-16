<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Desafio 40 Questões: Matemática na Prática</title>
    <style>
        :root {
            --primary: #2c3e50;
            --info: #2980b9;
            --success: #27ae60;
            --warning: #f39c12;
            --danger: #e74c3c;
            --bg: #f4f7f6;
        }

        body { font-family: 'Segoe UI', sans-serif; background: var(--bg); color: var(--primary); padding: 20px; }
        .container { max-width: 900px; margin: auto; background: white; padding: 30px; border-radius: 15px; box-shadow: 0 5px 15px rgba(0,0,0,0.1); }
        
        .header { text-align: center; border-bottom: 4px solid var(--info); margin-bottom: 30px; position: sticky; top: 0; background: white; z-index: 10; padding: 10px; }
        h2 { color: var(--info); border-left: 5px solid var(--info); padding-left: 10px; margin-top: 40px; background: #f9f9f9; }
        
        .question-card { background: #fff; border: 1px solid #eee; padding: 15px; margin: 15px 0; border-radius: 8px; }
        .input-group { display: flex; align-items: center; gap: 10px; margin-top: 10px; flex-wrap: wrap; }
        
        input { padding: 8px; border: 2px solid #ddd; border-radius: 5px; width: 100px; }
        button { padding: 8px 15px; background: var(--info); color: white; border: none; border-radius: 5px; cursor: pointer; font-weight: bold; }
        button:hover { background: #1c5980; }
        button:disabled { background: #ccc; }

        .feedback { font-weight: bold; font-size: 0.9em; }
        .correct { color: var(--success); }
        .try-again { color: var(--warning); }
        .wrong-final { color: var(--danger); }

        .score-float { position: fixed; top: 20px; right: 20px; background: var(--primary); color: white; padding: 15px; border-radius: 10px; box-shadow: 0 4px 10px rgba(0,0,0,0.2); z-index: 1000; }
    </style>
</head>
<body>

<div class="score-float">
    <strong>Conquistas:</strong> <span id="score">0</span> / 40
</div>

<div class="container">
    <div class="header">
        <h1>Matemática do Dia a Dia: 40 Desafios</h1>
        <p>Proporções e Razões | Tempo, Distância e Velocidade</p>
    </div>

    <h2>1. Proporções e Razões</h2>
    
    <div id="section-prop"></div>

    <h2>2. Tempo, Distância e Velocidade</h2>
    
    <div id="section-vel"></div>

    <div style="text-align: center; margin-top: 50px;">
        <button onclick="window.scrollTo({top: 0, behavior: 'smooth'})" style="background: var(--primary);">Voltar ao Topo</button>
    </div>
</div>

<script>
    const dataProp = [
        { q: "Se 5 canetas custam R$ 15, quanto custam 20 canetas?", a: 60 },
        { q: "Uma receita para 4 pessoas usa 2 xícaras de arroz. Para 10 pessoas, quantas xícaras?", a: 5 },
        { q: "Razão de 2 meninos para 3 meninas. Se há 18 meninas, quantos meninos há?", a: 12 },
        { q: "Escala 1:100. Se no desenho tem 8cm, quanto tem na realidade (em cm)?", a: 800 },
        { q: "Pintar 10m² gasta 2L de tinta. Quantos litros para 50m²?", a: 10 },
        { q: "Candidatos por vaga é 30:1. Se são 4 vagas, quantos candidatos?", a: 120 },
        { q: "Se 4kg de tomate custam R$ 24, qual o preço de 7kg?", a: 42 },
        { q: "Um muro de 15m precisa de 300 tijolos. Quantos tijolos para 5m?", a: 100 },
        { q: "Em 2 horas uma torneira enche 40L. Quanto enche em 5 horas?", a: 100 },
        { q: "Um prêmio de R$ 500 dividido na razão 2:3. Qual o valor da maior parte?", a: 300 },
        { q: "Se 3 camisas custam R$ 120, quanto custam 5 camisas?", a: 200 },
        { q: "Numa maquete 1:50, uma torre de 20cm representa quantos cm reais?", a: 1000 },
        { q: "Para 2 litros de suco usa-se 5 laranjas. Para 6 litros, quantas laranjas?", a: 15 },
        { q: "Se 8 pedreiros fazem um muro em 10 dias, 4 pedreiros fariam em quantos dias?", a: 20 },
        { q: "A razão entre tela e moldura é 5:1. Se a tela tem 50cm, quanto tem a moldura?", a: 10 },
        { q: "Se 100g de chocolate custam R$ 5, quanto custa 1kg (1000g)?", a: 50 },
        { q: "Num mapa 1:200.000, 2cm representam quantos km? (1km = 100.000cm)", a: 4 },
        { q: "Se 6 garrafas de água custam R$ 12, quanto custam 15 garrafas?", a: 30 },
        { q: "Um carro consome 10L para 120km. Quantos litros para 360km?", a: 30 },
        { q: "Em uma mistura de 10L, a razão água/suco é 4:1. Quantos litros são de suco?", a: 2 }
    ];

    const dataVel = [
        { q: "Um carro a 70 km/h viaja por 3 horas. Qual a distância?", a: 210 },
        { q: "Percorrer 200 km a 50 km/h leva quantas horas?", a: 4 },
        { q: "Um atleta corre 10 km em 1 hora. Qual a velocidade em km/h?", a: 10 },
        { q: "Avião a 800 km/h por 2,5 horas. Qual a distância?", a: 2000 },
        { q: "Distância de 450 km feita em 5 horas. Qual a velocidade média?", a: 90 },
        { q: "Se um ciclista faz 15 km/h, quanto tempo leva para fazer 60 km?", a: 4 },
        { q: "Um trem a 120 km/h viaja por 30 min (0,5h). Quantos km percorre?", a: 60 },
        { q: "Caminhar 20 km a 4 km/h leva quanto tempo?", a: 5 },
        { q: "Velocidade de 5 km/h por 6 horas. Distância total?", a: 30 },
        { q: "Distância 1000 km, velocidade 200 km/h. Tempo de viagem?", a: 5 },
        { q: "Um ônibus percorre 240 km em 3 horas. Velocidade média?", a: 80 },
        { q: "A 90 km/h, quantos km um carro faz em 4 horas?", a: 360 },
        { q: "Leva-se 2h para fazer 160 km. Qual a velocidade?", a: 80 },
        { q: "A 60 km/h, quanto tempo leva para percorrer 30 km?", a: 0.5 },
        { q: "Um foguete viaja a 10.000 km/h. Distância em 3 horas?", a: 30000 },
        { q: "Correr 5 km em 30 min (0,5h). Qual a velocidade em km/h?", a: 10 },
        { q: "Se a distância é 500m e o tempo é 50s, qual a velocidade (m/s)?", a: 10 },
        { q: "Um barco a 30 km/h leva 4 horas para chegar. Distância?", a: 120 },
        { q: "Para percorrer 12 km a 6 km/h, quanto tempo gasta?", a: 2 },
        { q: "Um carro faz 100 km em 1h 15min (1,25h). Velocidade média?", a: 80 }
    ];

    const attempts = {};
    let totalScore = 0;

    function renderQuestions(data, containerId, startIdx) {
        const container = document.getElementById(containerId);
        data.forEach((item, i) => {
            const id = startIdx + i;
            container.innerHTML += `
                <div class="question-card">
                    <p><strong>${id}.</strong> ${item.q}</p>
                    <div class="input-group">
                        <input type="number" step="any" id="q${id}" placeholder="Resposta">
                        <button onclick="check(${id}, ${item.a})" id="btn${id}">Verificar</button>
                        <span id="f${id}" class="feedback"></span>
                    </div>
                </div>
            `;
        });
    }

    function check(id, correct) {
        const input = document.getElementById('q' + id);
        const feedback = document.getElementById('f' + id);
        const btn = document.getElementById('btn' + id);
        const val = parseFloat(input.value);

        if (!attempts[id]) attempts[id] = 0;

        if (Math.abs(val - correct) < 0.01) {
            feedback.innerHTML = "✅ Correto!";
            feedback.className = "feedback success";
            input.disabled = true;
            btn.disabled = true;
            totalScore++;
            document.getElementById('score').innerText = totalScore;
        } else {
            attempts[id]++;
            if (attempts[id] === 1) {
                feedback.innerHTML = "❌ Errado. Tente mais uma vez!";
                feedback.className = "feedback try-again";
            } else {
                feedback.innerHTML = `❌ Resposta correta: ${correct}`;
                feedback.className = "feedback wrong-final";
                input.disabled = true;
                btn.disabled = true;
            }
        }
    }

    // Inicializar
    renderQuestions(dataProp, 'section-prop', 1);
    renderQuestions(dataVel, 'section-vel', 21);
</script>

</body>
</html>
