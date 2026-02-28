# vortex-academy
Site completo para academia de alta performance - HTML, CSS e JavaScript

<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>VÓRTEX | Academia de Alta Performance</title>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;600;700;900&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
    <style>
        :root{--black:#0a0a0a;--dark-blue:#0f172a;--graphite:#1e293b;--light-graphite:#334155;--accent-blue:#3b82f6;--accent-cyan:#06b6d4;--white:#f8fafc;--gray-text:#94a3b8;--success:#10b981;--warning:#f59e0b}
        *{margin:0;padding:0;box-sizing:border-box}
        body{font-family:'Inter',sans-serif;background:var(--black);color:var(--white);line-height:1.6;overflow-x:hidden}
        h1,h2,h3,h4,.brand{font-family:'Montserrat',sans-serif;font-weight:700}
        nav{position:fixed;top:0;width:100%;background:rgba(10,10,10,0.95);backdrop-filter:blur(10px);z-index:1000;padding:1rem 5%;border-bottom:1px solid var(--graphite)}
        .nav-container{max-width:1400px;margin:0 auto;display:flex;justify-content:space-between;align-items:center}
        .brand{font-size:1.8rem;font-weight:900;letter-spacing:4px;background:linear-gradient(135deg,var(--white) 0%,var(--accent-cyan) 100%);-webkit-background-clip:text;-webkit-text-fill-color:transparent;text-decoration:none}
        .nav-links{display:flex;gap:2rem;list-style:none}
        .nav-links a{color:var(--gray-text);text-decoration:none;font-weight:500;transition:color 0.3s;font-size:0.9rem;text-transform:uppercase;letter-spacing:1px}
        .nav-links a:hover{color:var(--accent-cyan)}
        .mobile-menu{display:none;flex-direction:column;gap:4px;cursor:pointer}
        .mobile-menu span{width:25px;height:2px;background:var(--white)}
        .hero{min-height:100vh;display:flex;align-items:center;justify-content:center;background:linear-gradient(135deg,var(--black) 0%,var(--dark-blue) 50%,var(--graphite) 100%);position:relative;overflow:hidden;padding:6rem 5% 4rem}
        .hero::before{content:'';position:absolute;top:-50%;right:-20%;width:800px;height:800px;background:radial-gradient(circle,rgba(6,182,212,0.1) 0%,transparent 70%);animation:pulse 4s ease-in-out infinite}
        @keyframes pulse{0%,100%{transform:scale(1);opacity:0.5}50%{transform:scale(1.1);opacity:0.8}}
        .hero-content{max-width:1400px;width:100%;display:grid;grid-template-columns:1fr 1fr;gap:4rem;align-items:center;position:relative;z-index:1}
        .hero-text h1{font-size:clamp(2.5rem,5vw,4.5rem);line-height:1.1;margin-bottom:1.5rem;font-weight:900}
        .hero-text h1 span{color:var(--accent-cyan);display:block}
        .hero-text p{font-size:1.25rem;color:var(--gray-text);margin-bottom:2rem;max-width:500px}
        .cta-buttons{display:flex;gap:1rem;flex-wrap:wrap}
        .btn{padding:1rem 2.5rem;border:none;font-family:'Montserrat',sans-serif;font-weight:600;text-transform:uppercase;letter-spacing:2px;cursor:pointer;transition:all 0.3s;text-decoration:none;display:inline-block;font-size:0.9rem}
        .btn-primary{background:linear-gradient(135deg,var(--accent-blue),var(--accent-cyan));color:var(--white);box-shadow:0 4px 20px rgba(6,182,212,0.3)}
        .btn-primary:hover{transform:translateY(-2px);box-shadow:0 6px 30px rgba(6,182,212,0.5)}
        .btn-secondary{background:transparent;color:var(--white);border:2px solid var(--light-graphite)}
        .btn-secondary:hover{border-color:var(--accent-cyan);color:var(--accent-cyan)}
        .hero-stats{display:grid;grid-template-columns:repeat(3,1fr);gap:2rem;margin-top:3rem}
        .stat-item{text-align:center}
        .stat-number{font-size:2.5rem;font-weight:900;color:var(--accent-cyan);display:block}
        .stat-label{font-size:0.875rem;color:var(--gray-text);text-transform:uppercase;letter-spacing:1px}
        .hero-visual{position:relative;height:600px;background:var(--graphite);border-radius:20px;overflow:hidden;box-shadow:0 25px 50px -12px rgba(0,0,0,0.5)}
        section{padding:6rem 5%;max-width:1400px;margin:0 auto}
        .section-header{text-align:center;margin-bottom:4rem}
        .section-header h2{font-size:clamp(2rem,4vw,3rem);margin-bottom:1rem;position:relative;display:inline-block}
        .section-header h2::after{content:'';position:absolute;bottom:-10px;left:50%;transform:translateX(-50%);width:60px;height:3px;background:linear-gradient(90deg,var(--accent-blue),var(--accent-cyan))}
        .section-header p{color:var(--gray-text);font-size:1.125rem;max-width:600px;margin:1.5rem auto 0}
        .about{background:var(--dark-blue);position:relative}
        .values-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:2rem}
        .value-card{background:rgba(30,41,59,0.5);border:1px solid var(--light-graphite);padding:2.5rem;border-radius:12px;transition:all 0.3s;backdrop-filter:blur(10px)}
        .value-card:hover{transform:translateY(-5px);border-color:var(--accent-cyan);box-shadow:0 10px 40px rgba(6,182,212,0.1)}
        .value-icon{width:60px;height:60px;background:linear-gradient(135deg,var(--accent-blue),var(--accent-cyan));border-radius:12px;display:flex;align-items:center;justify-content:center;margin-bottom:1.5rem;font-size:1.5rem}
        .value-card h3{font-size:1.25rem;margin-bottom:1rem}
        .value-card p{color:var(--gray-text);line-height:1.8}
        .plans-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(320px,1fr));gap:2rem}
        .plan-card{background:var(--graphite);border-radius:16px;padding:2.5rem;position:relative;border:2px solid transparent;transition:all 0.3s}
        .plan-card.featured{background:linear-gradient(135deg,var(--dark-blue),var(--graphite));border-color:var(--accent-cyan);transform:scale(1.05)}
        .plan-card.featured::before{content:'MAIS POPULAR';position:absolute;top:-12px;left:50%;transform:translateX(-50%);background:var(--accent-cyan);color:var(--black);padding:0.5rem 1.5rem;font-size:0.75rem;font-weight:700;letter-spacing:2px;border-radius:20px}
        .plan-card:hover{transform:translateY(-10px);box-shadow:0 20px 40px rgba(0,0,0,0.4)}
        .plan-card.featured:hover{transform:scale(1.05) translateY(-10px)}
        .plan-name{font-size:1.5rem;margin-bottom:0.5rem}
        .plan-price{font-size:3rem;font-weight:900;color:var(--accent-cyan);margin-bottom:0.5rem}
        .plan-price span{font-size:1rem;color:var(--gray-text);font-weight:400}
        .plan-features{list-style:none;margin:2rem 0}
        .plan-features li{padding:0.75rem 0;border-bottom:1px solid var(--light-graphite);display:flex;align-items:center;gap:0.75rem;color:var(--gray-text)}
        .plan-features li::before{content:'✓';color:var(--success);font-weight:700}
        .registration{background:linear-gradient(to bottom,var(--black),var(--dark-blue))}
        .form-container{max-width:800px;margin:0 auto;background:var(--graphite);padding:3rem;border-radius:20px;border:1px solid var(--light-graphite)}
        .form-grid{display:grid;grid-template-columns:1fr 1fr;gap:1.5rem}
        .form-group{display:flex;flex-direction:column}
        .form-group.full-width{grid-column:1 / -1}
        .form-group label{margin-bottom:0.5rem;font-weight:500;color:var(--gray-text);font-size:0.875rem;text-transform:uppercase;letter-spacing:1px}
        .form-group input,.form-group select,.form-group textarea{padding:1rem;background:var(--dark-blue);border:2px solid var(--light-graphite);border-radius:8px;color:var(--white);font-family:'Inter',sans-serif;transition:all 0.3s}
        .form-group input:focus,.form-group select:focus,.form-group textarea:focus{outline:none;border-color:var(--accent-cyan);box-shadow:0 0 0 3px rgba(6,182,212,0.1)}
        .radio-group{display:flex;gap:1rem;flex-wrap:wrap}
        .radio-option{display:flex;align-items:center;gap:0.5rem;cursor:pointer;padding:0.5rem 1rem;background:var(--dark-blue);border-radius:6px;border:2px solid var(--light-graphite);transition:all 0.3s}
        .radio-option:hover{border-color:var(--accent-cyan)}
        .scheduling{background:var(--dark-blue)}
        .schedule-calendar{background:var(--graphite);border-radius:20px;padding:2rem;border:1px solid var(--light-graphite)}
        .calendar-header{display:flex;justify-content:space-between;align-items:center;margin-bottom:2rem}
        .calendar-grid{display:grid;grid-template-columns:repeat(7,1fr);gap:0.5rem}
        .calendar-day-header{text-align:center;padding:1rem;font-weight:600;color:var(--gray-text);font-size:0.875rem;text-transform:uppercase}
        .calendar-day{aspect-ratio:1;display:flex;flex-direction:column;align-items:center;justify-content:center;background:var(--dark-blue);border-radius:8px;cursor:pointer;transition:all 0.3s;border:2px solid transparent;position:relative}
        .calendar-day:hover:not(.disabled){border-color:var(--accent-cyan);transform:scale(1.05)}
        .calendar-day.selected{background:var(--accent-cyan);color:var(--black);font-weight:700}
        .calendar-day.has-slot::after{content:'';position:absolute;bottom:6px;width:4px;height:4px;background:var(--accent-cyan);border-radius:50%}
        .calendar-day.disabled{opacity:0.3;cursor:not-allowed}
        .time-slots{display:grid;grid-template-columns:repeat(auto-fill,minmax(120px,1fr));gap:1rem}
        .time-slot{padding:1rem;background:var(--dark-blue);border:2px solid var(--light-graphite);border-radius:8px;text-align:center;cursor:pointer;transition:all 0.3s}
        .time-slot:hover{border-color:var(--accent-cyan);color:var(--accent-cyan)}
        .time-slot.selected{background:var(--accent-cyan);border-color:var(--accent-cyan);color:var(--black);font-weight:600}
        .blog-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(350px,1fr));gap:2rem}
        .blog-card{background:var(--graphite);border-radius:16px;overflow:hidden;border:1px solid var(--light-graphite);transition:all 0.3s}
        .blog-card:hover{transform:translateY(-5px);box-shadow:0 15px 30px rgba(0,0,0,0.3)}
        .blog-image{height:200px;background:linear-gradient(135deg,var(--dark-blue),var(--light-graphite));display:flex;align-items:center;justify-content:center;font-size:3rem}
        .blog-content{padding:1.5rem}
        .blog-tag{display:inline-block;padding:0.25rem 0.75rem;background:rgba(6,182,212,0.1);color:var(--accent-cyan);font-size:0.75rem;font-weight:600;text-transform:uppercase;letter-spacing:1px;border-radius:20px;margin-bottom:1rem}
        .blog-card h3{font-size:1.25rem;margin-bottom:0.75rem;line-height:1.4}
        .blog-card p{color:var(--gray-text);font-size:0.95rem;line-height:1.6}
        .blog-meta{display:flex;gap:1rem;margin-top:1.5rem;font-size:0.875rem;color:var(--gray-text)}
        footer{background:var(--dark-blue);padding:4rem 5% 2rem;border-top:1px solid var(--graphite)}
        .footer-content{max-width:1400px;margin:0 auto;display:grid;grid-template-columns:2fr 1fr 1fr 1fr;gap:4rem}
        .footer-brand .brand{margin-bottom:1rem;display:inline-block}
        .footer-brand p{color:var(--gray-text);line-height:1.8}
        .footer-links h4{margin-bottom:1.5rem;color:var(--white)}
        .footer-links ul{list-style:none}
        .footer-links li{margin-bottom:0.75rem}
        .footer-links a{color:var(--gray-text);text-decoration:none;transition:color 0.3s}
        .footer-links a:hover{color:var(--accent-cyan)}
        .footer-bottom{max-width:1400px;margin:3rem auto 0;padding-top:2rem;border-top:1px solid var(--graphite);text-align:center;color:var(--gray-text);font-size:0.875rem}
        .modal{display:none;position:fixed;top:0;left:0;width:100%;height:100%;background:rgba(0,0,0,0.8);z-index:2000;align-items:center;justify-content:center;backdrop-filter:blur(5px)}
        .modal.active{display:flex}
        .modal-content{background:var(--graphite);padding:2rem;border-radius:16px;max-width:500px;width:90%;border:1px solid var(--light-graphite);text-align:center}
        .modal-icon{width:80px;height:80px;background:linear-gradient(135deg,var(--accent-blue),var(--accent-cyan));border-radius:50%;display:flex;align-items:center;justify-content:center;margin:0 auto 1.5rem;font-size:2rem}
        @media(max-width:1024px){.hero-content{grid-template-columns:1fr;text-align:center}.hero-text p{margin-left:auto;margin-right:auto}.footer-content{grid-template-columns:1fr 1fr}}
        @media(max-width:768px){.nav-links{display:none;position:absolute;top:100%;left:0;width:100%;background:var(--black);flex-direction:column;padding:2rem;border-top:1px solid var(--graphite)}.nav-links.active{display:flex}.mobile-menu{display:flex}.hero-visual{height:300px;order:-1}.form-grid{grid-template-columns:1fr}.plan-card.featured{transform:scale(1)}.plan-card.featured:hover{transform:scale(1) translateY(-10px)}.footer-content{grid-template-columns:1fr}}
        .fade-in{opacity:0;transform:translateY(30px);transition:all 0.8s ease-out}.fade-in.visible{opacity:1;transform:translateY(0)}
        ::-webkit-scrollbar{width:10px}::-webkit-scrollbar-track{background:var(--black)}::-webkit-scrollbar-thumb{background:var(--graphite);border-radius:5px}::-webkit-scrollbar-thumb:hover{background:var(--light-graphite)}
    </style>
</head>
<body>
    <nav>
        <div class="nav-container">
            <a href="#" class="brand">VÓRTEX</a>
            <ul class="nav-links" id="navLinks">
                <li><a href="#home">Início</a></li>
                <li><a href="#about">Sobre</a></li>
                <li><a href="#plans">Planos</a></li>
                <li><a href="#register">Matrícula</a></li>
                <li><a href="#schedule">Agendar</a></li>
                <li><a href="#blog">Blog</a></li>
            </ul>
            <div class="mobile-menu" onclick="toggleMenu()">
                <span></span><span></span><span></span>
            </div>
        </div>
    </nav>

    <section class="hero" id="home">
        <div class="hero-content">
            <div class="hero-text">
                <h1>FORÇA CENTRÍPETA <span>PARA SUA EVOLUÇÃO</span></h1>
                <p>Na VÓRTEX, não treinamos corpos. Forjamos disciplina, construímos resiliência e transformamos limites em conquistas.</p>
                <div class="cta-buttons">
                    <a href="#register" class="btn btn-primary">Começar Agora</a>
                    <a href="#plans" class="btn btn-secondary">Ver Planos</a>
                </div>
                <div class="hero-stats">
                    <div class="stat-item"><span class="stat-number">2.500+</span><span class="stat-label">Atletas</span></div>
                    <div class="stat-item"><span class="stat-number">15</span><span class="stat-label">Treinadores</span></div>
                    <div class="stat-item"><span class="stat-number">98%</span><span class="stat-label">Satisfação</span></div>
                </div>
            </div>
            <div class="hero-visual">
                <div style="width:100%;height:100%;display:flex;align-items:center;justify-content:center;color:#94a3b8;font-size:1.2rem;text-align:center;padding:2rem;">
                    [Área para imagem de alta performance - Atleta em treino funcional]
                </div>
            </div>
        </div>
    </section>

    <section class="about" id="about">
        <div class="section-header fade-in">
            <h2>MISSÃO E VALORES</h2>
            <p>Construímos mais que músculos. Desenvolvemos caráter, disciplina e mentalidade de campeão através do movimento intencional.</p>
        </div>
        <div class="values-grid">
            <div class="value-card fade-in">
                <div class="value-icon">⚡</div>
                <h3>Disciplina Inabalável</h3>
                <p>A consistência vence a intensidade. Nossos métodos são baseados em protocolos científicos que priorizam a progressão gradual e sustentável, eliminando achismos e promovendo resultados duradouros.</p>
            </div>
            <div class="value-card fade-in">
                <div class="value-icon">🎯</div>
                <h3>Foco na Evolução</h3>
                <p>Cada treino é uma oportunidade de superar quem você foi ontem. Utilizamos tecnologia de bioimpedância e avaliações mensais para quantificar sua transformação de forma objetiva.</p>
            </div>
            <div class="value-card fade-in">
                <div class="value-icon">🛡️</div>
                <h3>Respeito ao Corpo</h3>
                <p>Força sem saúde é fracasso. Nossos treinadores são especialistas em biomecânica e fisiologia do exercício, garantindo execuções perfeitas que maximizam resultados e minimizam lesões.</p>
            </div>
            <div class="value-card fade-in">
                <div class="value-icon">🤝</div>
                <h3>Comunidade Vórtex</h3>
                <p>Aqui, você não treina sozinho. Nossa tribu é formada por indivíduos comprometidos que se impulsionam mutuamente, criando um ambiente de competitividade saudável e apoio incondicional.</p>
            </div>
            <div class="value-card fade-in">
                <div class="value-icon">📊</div>
                <h3>Dados e Performance</h3>
                <p>O que não é medido, não é gerenciado. Todas as sessões são monitoradas via app próprio, permitindo análise de volume, intensidade e recuperação para otimização contínua.</p>
            </div>
            <div class="value-card fade-in">
                <div class="value-icon">🧠</div>
                <h3>Mentalidade de Ferro</h3>
                <p>O corpo segue a mente. Oferecemos workshops mensais de psicologia do esporte, desenvolvendo resiliência, foco e gestão de estresse para performance dentro e fora da academia.</p>
            </div>
        </div>
    </section>

    <section id="plans">
        <div class="section-header fade-in">
            <h2>PLANOS E INVESTIMENTO</h2>
            <p>Escolha sua frequência de treino. Todos os planos incluem acesso à área de musculação, cardio e vestiários premium.</p>
        </div>
        <div class="plans-grid">
            <div class="plan-card fade-in">
                <h3 class="plan-name">STARTER</h3>
                <div class="plan-price">R$ 129<span>/mês</span></div>
                <p style="color:#94a3b8;font-size:0.9rem;">Ideal para iniciantes</p>
                <ul class="plan-features">
                    <li>3x por semana</li>
                    <li>Acesso livre 6h-22h</li>
                    <li>Avaliação física mensal</li>
                    <li>App de treinos básico</li>
                    <li>1 aula experimental/semana</li>
                </ul>
                <button class="btn btn-secondary" style="width:100%;" onclick="selectPlan('starter')">Selecionar</button>
            </div>
            <div class="plan-card featured fade-in">
                <h3 class="plan-name">ATHLETE</h3>
                <div class="plan-price">R$ 199<span>/mês</span></div>
                <p style="color:#94a3b8;font-size:0.9rem;">Nosso plano mais popular</p>
                <ul class="plan-features">
                    <li>5x por semana</li>
                    <li>Acesso livre 5h-23h</li>
                    <li>Avaliação física quinzenal</li>
                    <li>App completo + wearable</li>
                    <li>Aulas coletivas ilimitadas</li>
                    <li>1 sessão personal/mês</li>
                    <li>Nutricionista (1ª consulta)</li>
                </ul>
                <button class="btn btn-primary" style="width:100%;" onclick="selectPlan('athlete')">Selecionar</button>
            </div>
            <div class="plan-card fade-in">
                <h3 class="plan-name">ELITE</h3>
                <div class="plan-price">R$ 349<span>/mês</span></div>
                <p style="color:#94a3b8;font-size:0.9rem;">Para atletas de alta performance</p>
                <ul class="plan-features">
                    <li>Acesso ilimitado 24h</li>
                    <li>Avaliações semanais</li>
                    <li>App premium + relatórios</li>
                    <li>4 sessões personal/mês</li>
                    <li>Nutricionista mensal</li>
                    <li>Fisioterapia preventiva</li>
                    <li>Área VIP e armário exclusivo</li>
                </ul>
                <button class="btn btn-secondary" style="width:100%;" onclick="selectPlan('elite')">Selecionar</button>
            </div>
        </div>
    </section>

    <section class="registration" id="register">
        <div class="section-header fade-in">
            <h2>MATRÍCULA ONLINE</h2>
            <p>Preencha seus dados e inicie sua transformação. Processo 100% digital, sem burocracia.</p>
        </div>
        <div class="form-container fade-in">
            <form id="registrationForm" onsubmit="handleRegistration(event)">
                <div class="form-grid">
                    <div class="form-group">
                        <label for="nome">Nome Completo</label>
                        <input type="text" id="nome" required placeholder="João Silva">
                    </div>
                    <div class="form-group">
                        <label for="email">E-mail</label>
                        <input type="email" id="email" required placeholder="joao@email.com">
                    </div>
                    <div class="form-group">
                        <label for="telefone">Telefone</label>
                        <input type="tel" id="telefone" required placeholder="(11) 99999-9999">
                    </div>
                    <div class="form-group">
                        <label for="cpf">CPF</label>
                        <input type="text" id="cpf" required placeholder="000.000.000-00">
                    </div>
                    <div class="form-group">
                        <label for="nascimento">Data de Nascimento</label>
                        <input type="date" id="nascimento" required>
                    </div>
                    <div class="form-group">
                        <label for="plano">Plano Selecionado</label>
                        <select id="plano" required>
                            <option value="">Selecione um plano</option>
                            <option value="starter">Starter - R$129/mês</option>
                            <option value="athlete">Athlete - R$199/mês</option>
                            <option value="elite">Elite - R$349/mês</option>
                        </select>
                    </div>
                    <div class="form-group full-width">
                        <label>Objetivo Principal</label>
                        <div class="radio-group">
                            <label class="radio-option"><input type="radio" name="objetivo" value="hipertrofia" checked><span>Hipertrofia</span></label>
                            <label class="radio-option"><input type="radio" name="objetivo" value="emagrecimento"><span>Emagrecimento</span></label>
                            <label class="radio-option"><input type="radio" name="objetivo" value="condicionamento"><span>Condicionamento</span></label>
                            <label class="radio-option"><input type="radio" name="objetivo" value="reabilitacao"><span>Reabilitação</span></label>
                        </div>
                    </div>
                    <div class="form-group full-width">
                        <label for="observacoes">Observações Médicas (opcional)</label>
                        <textarea id="observacoes" rows="3" placeholder="Lesões prévias, condições especiais..."></textarea>
                    </div>
                </div>
                <button type="submit" class="btn btn-primary" style="width:100%;margin-top:2rem;padding:1.2rem;">Confirmar Matrícula</button>
            </form>
        </div>
    </section>

    <section class="scheduling" id="schedule">
        <div class="section-header fade-in">
            <h2>AGENDAMENTO DE TREINO</h2>
            <p>Reserve seu horário e garanta sua vaga. Sistema de check-in digital para controle de lotação.</p>
        </div>
        <div class="schedule-calendar fade-in">
            <div class="calendar-header">
                <h3>Março 2026</h3>
                <div style="display:flex;gap:1rem;">
                    <button class="btn btn-secondary" style="padding:0.5rem 1rem;">&lt;</button>
                    <button class="btn btn-secondary" style="padding:0.5rem 1rem;">&gt;</button>
                </div>
            </div>
            <div class="calendar-grid">
                <div class="calendar-day-header">Dom</div>
                <div class="calendar-day-header">Seg</div>
                <div class="calendar-day-header">Ter</div>
                <div class="calendar-day-header">Qua</div>
                <div class="calendar-day-header">Qui</div>
                <div class="calendar-day-header">Sex</div>
                <div class="calendar-day-header">Sáb</div>
                <div class="calendar-day disabled">23</div>
                <div class="calendar-day disabled">24</div>
                <div class="calendar-day disabled">25</div>
                <div class="calendar-day disabled">26</div>
                <div class="calendar-day disabled">27</div>
                <div class="calendar-day has-slot" onclick="selectDate(this,28)">28</div>
                <div class="calendar-day has-slot" onclick="selectDate(this,1)">1</div>
                <div class="calendar-day has-slot" onclick="selectDate(this,2)">2</div>
                <div class="calendar-day has-slot" onclick="selectDate(this,3)">3</div>
                <div class="calendar-day has-slot" onclick="selectDate(this,4)">4</div>
                <div class="calendar-day has-slot" onclick="selectDate(this,5)">5</div>
                <div class="calendar-day has-slot" onclick="selectDate(this,6)">6</div>
                <div class="calendar-day has-slot" onclick="selectDate(this,7)">7</div>
            </div>
            <div id="timeSlots" style="margin-top:2rem;display:none;">
                <h4 style="margin-bottom:1rem;color:#06b6d4;">Horários Disponíveis - <span id="selectedDate"></span></h4>
                <div class="time-slots">
                    <div class="time-slot" onclick="selectTime(this)">06:00</div>
                    <div class="time-slot" onclick="selectTime(this)">07:00</div>
                    <div class="time-slot" onclick="selectTime(this)">08:00</div>
                    <div class="time-slot" onclick="selectTime(this)">09:00</div>
                    <div class="time-slot" onclick="selectTime(this)">18:00</div>
                    <div class="time-slot" onclick="selectTime(this)">19:00</div>
                    <div class="time-slot" onclick="selectTime(this)">20:00</div>
                    <div class="time-slot" onclick="selectTime(this)">21:00</div>
                </div>
                <button class="btn btn-primary" style="margin-top:2rem;width:100%;" onclick="confirmSchedule()">Confirmar Agendamento</button>
            </div>
        </div>
    </section>

    <section id="blog">
        <div class="section-header fade-in">
            <h2>BLOG VÓRTEX</h2>
            <p>Conteúdo técnico e dicas de nossos especialistas para otimizar seus resultados.</p>
        </div>
        <div class="blog-grid">
            <article class="blog-card fade-in">
                <div class="blog-image">🏋️</div>
                <div class="blog-content">
                    <span class="blog-tag">Treino</span>
                    <h3>Progressão de Carga: A Ciência do Crescimento Muscular</h3>
                    <p>Entenda como manipular volume e intensidade para quebrar platôs de treino. Análise dos princípios de supercompensação.</p>
                    <div class="blog-meta"><span>Por Dr. Carlos Mendes</span><span>•</span><span>15 min de leitura</span></div>
                </div>
            </article>
            <article class="blog-card fade-in">
                <div class="blog-image">🥗</div>
                <div class="blog-content">
                    <span class="blog-tag">Nutrição</span>
                    <h3>Janela Anabólica: Mito ou Realidade?</h3>
                    <p>Revisão meta-analítica sobre timing de proteína e carboidratos pós-treino. O que a ciência atual diz.</p>
                    <div class="blog-meta"><span>Por Dra. Ana Paula</span><span>•</span><span>10 min de leitura</span></div>
                </div>
            </article>
            <article class="blog-card fade-in">
                <div class="blog-image">🧘</div>
                <div class="blog-content">
                    <span class="blog-tag">Recuperação</span>
                    <h3>Sono e Performance: O Hormônio do Crescimento</h3>
                    <p>Como a privação de sono afeta cortisol, testosterona e GH. Protocolos de higiene do sono para atletas.</p>
                    <div class="blog-meta"><span>Por Dr. Roberto Lima</span><span>•</span><span>12 min de leitura</span></div>
                </div>
            </article>
            <article class="blog-card fade-in">
                <div class="blog-image">❤️</div>
                <div class="blog-content">
                    <span class="blog-tag">Saúde</span>
                    <h3>Zone 2 Training: O Cardio que Queima Gordura</h3>
                    <p>Por que treinar na zona 2 de frequência cardíaca pode ser mais efetivo que HIIT excessivo.</p>
                    <div class="blog-meta"><span>Por Coach Marina</span><span>•</span><span>8 min de leitura</span></div>
                </div>
            </article>
            <article class="blog-card fade-in">
                <div class="blog-image">🦴</div>
                <div class="blog-content">
                    <span class="blog-tag">Prevenção</span>
                    <h3>Mobilidade de Quadril: A Base do Agachamento</h3>
                    <p>Drills específicos para abrir amplitude de movimento e eliminar compensações lombares.</p>
                    <div class="blog-meta"><span>Por Fisio Ricardo</span><span>•</span><span>6 min de leitura</span></div>
                </div>
            </article>
            <article class="blog-card fade-in">
                <div class="blog-image">🧠</div>
                <div class="blog-content">
                    <span class="blog-tag">Mentalidade</span>
                    <h3>Disciplina vs Motivação: Construindo Hábitos</h3>
                    <p>Estratégias comportamentais para manter consistência quando a motivação natural diminui.</p>
                    <div class="blog-meta"><span>Por Psic. Fernando</span><span>•</span><span>9 min de leitura</span></div>
                </div>
            </article>
        </div>
    </section>

    <section id="admin">
        <div class="section-header fade-in">
            <h2>PAINEL ADMINISTRATIVO</h2>
            <p>Visão geral da operação. Sistema de gestão integrado.</p>
        </div>
        <div class="admin-panel fade-in" style="background:var(--black);border:2px solid var(--accent-cyan);border-radius:20px;padding:2rem;margin-top:2rem;">
            <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:2rem;padding-bottom:1rem;border-bottom:1px solid var(--graphite);">
                <h3 style="color:var(--accent-cyan);">Dashboard Vórtex</h3>
                <button class="btn btn-primary" style="padding:0.5rem 1rem;font-size:0.8rem;">Exportar Relatório</button>
            </div>
            <div style="display:flex;gap:1rem;margin-bottom:2rem;">
                <button class="admin-tab active" onclick="switchTab('alunos')" style="padding:0.75rem 1.5rem;background:var(--accent-cyan);color:var(--black);border:none;border-radius:8px;font-weight:600;cursor:pointer;">Alunos Ativos</button>
                <button class="admin-tab" onclick="switchTab('agendamentos')" style="padding:0.75rem 1.5rem;background:var(--graphite);color:var(--gray-text);border:none;border-radius:8px;font-weight:500;cursor:pointer;">Agendamentos Hoje</button>
                <button class="admin-tab" onclick="switchTab('financeiro')" style="padding:0.75rem 1.5rem;background:var(--graphite);color:var(--gray-text);border:none;border-radius:8px;font-weight:500;cursor:pointer;">Financeiro</button>
            </div>
            <div id="alunos" class="admin-content active">
                <table style="width:100%;border-collapse:collapse;">
                    <thead>
                        <tr>
                            <th style="padding:1rem;text-align:left;border-bottom:1px solid var(--graphite);color:var(--accent-cyan);font-size:0.875rem;text-transform:uppercase;">Matrícula</th>
                            <th style="padding:1rem;text-align:left;border-bottom:1px solid var(--graphite);color:var(--accent-cyan);font-size:0.875rem;text-transform:uppercase;">Nome</th>
                            <th style="padding:1rem;text-align:left;border-bottom:1px solid var(--graphite);color:var(--accent-cyan);font-size:0.875rem;text-transform:uppercase;">Plano</th>
                            <th style="padding:1rem;text-align:left;border-bottom:1px solid var(--graphite);color:var(--accent-cyan);font-size:0.875rem;text-transform:uppercase;">Último Acesso</th>
                            <th style="padding:1rem;text-align:left;border-bottom:1px solid var(--graphite);color:var(--accent-cyan);font-size:0.875rem;text-transform:uppercase;">Status</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td style="padding:1rem;border-bottom:1px solid var(--graphite);color:var(--gray-text);">#2024001</td>
                            <td style="padding:1rem;border-bottom:1px solid var(--graphite);color:var(--gray-text);">Carlos Eduardo Silva</td>
                            <td style="padding:1rem;border-bottom:1px solid var(--graphite);color:var(--gray-text);">Athlete</td>
                            <td style="padding:1rem;border-bottom:1px solid var(--graphite);color:var(--gray-text);">Hoje, 07:30</td>
                            <td style="padding:1rem;border-bottom:1px solid var(--graphite);"><span style="padding:0.25rem 0.75rem;background:rgba(16,185,129,0.2);color:var(--success);border-radius:20px;font-size:0.75rem;font-weight:600;">Ativo</span></td>
                        </tr>
                        <tr>
                            <td style="padding:1rem;border-bottom:1px solid var(--graphite);color:var(--gray-text);">#2024089</td>
                            <td style="padding:1rem;border-bottom:1px solid var(--graphite);color:var(--gray-text);">Mariana Costa</td>
                            <td style="padding:1rem;border-bottom:1px solid var(--graphite);color:var(--gray-text);">Elite</td>
                            <td style="padding:1rem;border-bottom:1px solid var(--graphite);color:var(--gray-text);">Ontem, 19:45</td>
                            <td style="padding:1rem;border-bottom:1px solid var(--graphite);"><span style="padding:0.25rem 0.75rem;background:rgba(16,185,129,0.2);color:var(--success);border-radius:20px;font-size:0.75rem;font-weight:600;">Ativo</span></td>
                        </tr>
                        <tr>
                            <td style="padding:1rem;border-bottom:1px solid var(--graphite);color:var(--gray-text);">#2024156</td>
                            <td style="padding:1rem;border-bottom:1px solid var(--graphite);color:var(--gray-text);">Roberto Almeida</td>
                            <td style="padding:1rem;border-bottom:1px solid var(--graphite);color:var(--gray-text);">Starter</td>
                            <td style="padding:1rem;border-bottom:1px solid var(--graphite);color:var(--gray-text);">3 dias atrás</td>
                            <td style="padding:1rem;border-bottom:1px solid var(--graphite);"><span style="padding:0.25rem 0.75rem;background:rgba(245,158,11,0.2);color:var(--warning);border-radius:20px;font-size:0.75rem;font-weight:600;">Inadimplente</span></td>
                        </tr>
                        <tr>
                            <td style="padding:1rem;border-bottom:1px solid var(--graphite);color:var(--gray-text);">#2024234</td>
                            <td style="padding:1rem;border-bottom:1px solid var(--graphite);color:var(--gray-text);">Fernanda Lima</td>
                            <td style="padding:1rem;border-bottom:1px solid var(--graphite);color:var(--gray-text);">Athlete</td>
                            <td style="padding:1rem;border-bottom:1px solid var(--graphite);color:var(--gray-text);">Hoje, 06:15</td>
                            <td style="padding:1rem;border-bottom:1px solid var(--graphite);"><span style="padding:0.25rem 0.75rem;background:rgba(16,185,129,0.2);color:var(--success);border-radius:20px;font-size:0.75rem;font-weight:600;">Ativo</span></td>
                        </tr>
                    </tbody>
                </table>
            </div>
            <div id="agendamentos" class="admin-content" style="display:none;">
                <table style="width:100%;border-collapse:collapse;">
                    <thead>
                        <tr>
                            <th style="padding:1rem;text-align:left;border-bottom:1px solid var(--graphite);color:var(--accent-cyan);">Horário</th>
                            <th style="padding:1rem;text-align:left;border-bottom:1px solid var(--graphite);color:var(--accent-cyan);">Aluno</th>
                            <th style="padding:1rem;text-align:left;border-bottom:1px solid var(--graphite);color:var(--accent-cyan);">Tipo</th>
                            <th style="padding:1rem;text-align:left;border-bottom:1px solid var(--graphite);color:var(--accent-cyan);">Treinador</th>
                            <th style="padding:1rem;text-align:left;border-bottom:1px solid var(--graphite);color:var(--accent-cyan);">Status</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td style="padding:1rem;border-bottom:1px solid var(--graphite);color:var(--gray-text);">06:00</td>
                            <td style="padding:1rem;border-bottom:1px solid var(--graphite);color:var(--gray-text);">João Pedro</td>
                            <td style="padding:1rem;border-bottom:1px solid var(--graphite);color:var(--gray-text);">Musculação</td>
                            <td style="padding:1rem;border-bottom:1px solid var(--graphite);color:var(--gray-text);">Coach Marcos</td>
                            <td style="padding:1rem;border-bottom:1px solid var(--graphite);"><span style="padding:0.25rem 0.75rem;background:rgba(16,185,129,0.2);color:var(--success);border-radius:20px;font-size:0.75rem;">Confirmado</span></td>
                        </tr>
                        <tr>
                            <td style="padding:1rem;border-bottom:1px solid var(--graphite);color:var(--gray-text);">07:00</td>
                            <td style="padding:1rem;border-bottom:1px solid var(--graphite);color:var(--gray-text);">Amanda Souza</td>
                            <td style="padding:1rem;border-bottom:1px solid var(--graphite);color:var(--gray-text);">Personal</td>
                            <td style="padding:1rem;border-bottom:1px solid var(--graphite);color:var(--gray-text);">Coach Julia</td>
                            <td style="padding:1rem;border-bottom:1px solid var(--graphite);"><span style="padding:0.25rem 0.75rem;background:rgba(16,185,129,0.2);color:var(--success);border-radius:20px;font-size:0.75rem;">Confirmado</span></td>
                        </tr>
                    </tbody>
                </table>
            </div>
            <div id="financeiro" class="admin-content" style="display:none;">
                <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:2rem;margin-bottom:2rem;">
                    <div style="background:var(--dark-blue);padding:1.5rem;border-radius:12px;">
                        <div style="color:var(--gray-text);font-size:0.875rem;margin-bottom:0.5rem;">Receita Mensal</div>
                        <div style="font-size:1.5rem;font-weight:700;color:var(--success);">R$ 127.450,00</div>
                    </div>
                    <div style="background:var(--dark-blue);padding:1.5rem;border-radius:12px;">
                        <div style="color:var(--gray-text);font-size:0.875rem;margin-bottom:0.5rem;">Taxa de Inadimplência</div>
                        <div style="font-size:1.5rem;font-weight:700;color:var(--warning);">3.2%</div>
                    </div>
                    <div style="background:var(--dark-blue);padding:1.5rem;border-radius:12px;">
                        <div style="color:var(--gray-text);font-size:0.875rem;margin-bottom:0.5rem;">Novas Matrículas</div>
                        <div style="font-size:1.5rem;font-weight:700;color:var(--accent-cyan);">+24 este mês</div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <footer>
        <div class="footer-content">
            <div class="footer-brand">
                <a href="#" class="brand">VÓRTEX</a>
                <p>Forjando atletas desde 2018. Nossa missão é transformar vidas através da disciplina, ciência e comunidade. Venha fazer parte da evolução.</p>
            </div>
            <div class="footer-links">
                <h4>Institucional</h4>
                <ul>
                    <li><a href="#about">Sobre Nós</a></li>
                    <li><a href="#">Equipe</a></li>
                    <li><a href="#">Carreiras</a></li>
                    <li><a href="#blog">Blog</a></li>
                </ul>
            </div>
            <div class="footer-links">
                <h4>Serviços</h4>
                <ul>
                    <li><a href="#plans">Planos</a></li>
                    <li><a href="#">Personal Trainer</a></li>
                    <li><a href="#">Nutrição</a></li>
                    <li><a href="#">Fisioterapia</a></li>
                </ul>
            </div>
            <div class="footer-links">
                <h4>Contato</h4>
                <ul>
                    <li><a href="#">contato@vortex.academy</a></li>
                    <li><a href="#">(11) 99999-9999</a></li>
                    <li><a href="#">Av. Paulista, 1000 - SP</a></li>
                    <li><a href="#">Instagram @vortex.academy</a></li>
                </ul>
            </div>
        </div>
        <div class="footer-bottom">
            <p>&copy; 2026 Vórtex Academy. Todos os direitos reservados. | Open Source Project</p>
        </div>
    </footer>

    <div class="modal" id="successModal">
        <div class="modal-content">
            <div class="modal-icon">✓</div>
            <h3 id="modalTitle">Sucesso!</h3>
            <p id="modalMessage">Operação realizada com sucesso.</p>
            <button class="btn btn-primary" onclick="closeModal()" style="margin-top:1.5rem;">OK</button>
        </div>
    </div>

    <script>
        function toggleMenu(){document.getElementById('navLinks').classList.toggle('active')}
        document.querySelectorAll('a[href^="#"]').forEach(anchor=>{anchor.addEventListener('click',function(e){e.preventDefault();const target=document.querySelector(this.getAttribute('href'));if(target){target.scrollIntoView({behavior:'smooth',block:'start'});document.getElementById('navLinks').classList.remove('active')}})});
        const observerOptions={threshold:0.1,rootMargin:'0px 0px -50px 0px'};
        const observer=new IntersectionObserver((entries)=>{entries.forEach(entry=>{if(entry.isIntersecting){entry.target.classList.add('visible')}})},observerOptions);
        document.querySelectorAll('.fade-in').forEach(el=>observer.observe(el));
        function selectPlan(plan){document.getElementById('plano').value=plan;document.getElementById('register').scrollIntoView({behavior:'smooth'});showModal('Plano Selecionado',`Você selecionou o plano ${plan.toUpperCase()}. Complete sua matrícula abaixo.`)}
        function handleRegistration(e){e.preventDefault();const formData={nome:document.getElementById('nome').value,email:document.getElementById('email').value,telefone:document.getElementById('telefone').value,cpf:document.getElementById('cpf').value,nascimento:document.getElementById('nascimento').value,plano:document.getElementById('plano').value,objetivo:document.querySelector('input[name="objetivo"]:checked').value,observacoes:document.getElementById('observacoes').value};console.log('Dados da matrícula:',formData);showModal('Matrícula Realizada!',`Bem-vindo à Vórtex, ${formData.nome.split(' ')[0]}! Seu cadastro foi confirmado. Enviamos um e-mail para ${formData.email} com os próximos passos.`);document.getElementById('registrationForm').reset()}
        let selectedDate=null;let selectedTime=null;
        function selectDate(element,day){document.querySelectorAll('.calendar-day').forEach(d=>d.classList.remove('selected'));element.classList.add('selected');selectedDate=day;document.getElementById('selectedDate').textContent=`${day}/03/2026`;document.getElementById('timeSlots').style.display='block';document.querySelectorAll('.time-slot').forEach(t=>t.classList.remove('selected'));selectedTime=null}
        function selectTime(element){document.querySelectorAll('.time-slot').forEach(t=>t.classList.remove('selected'));element.classList.add('selected');selectedTime=element.textContent}
        function confirmSchedule(){if(!selectedDate||!selectedTime){alert('Por favor, selecione uma data e horário.');return}showModal('Agendamento Confirmado',`Seu treino foi agendado para ${selectedDate}/03/2026 às ${selectedTime}. Check-in digital habilitado.`)}
        function switchTab(tabName){document.querySelectorAll('.admin-tab').forEach(tab=>{tab.style.background='var(--graphite)';tab.style.color='var(--gray-text)'});event.target.style.background='var(--accent-cyan)';event.target.style.color='var(--black)';document.querySelectorAll('.admin-content').forEach(content=>content.style.display='none');document.getElementById(tabName).style.display='block'}
        function showModal(title,message){document.getElementById('modalTitle').textContent=title;document.getElementById('modalMessage').textContent=message;document.getElementById('successModal').classList.add('active')}
        function closeModal(){document.getElementById('successModal').classList.remove('active')}
        document.getElementById('successModal').addEventListener('click',function(e){if(e.target===this)closeModal()});
        document.getElementById('telefone').addEventListener('input',function(e){let value=e.target.value.replace(/\D/g,'');if(value.length>11)value=value.slice(0,11);if(value.length>7){value=`(${value.slice(0,2)}) ${value.slice(2,7)}-${value.slice(7)}`}else if(value.length>2){value=`(${value.slice(0,2)}) ${value.slice(2)}`}e.target.value=value});
        document.getElementById('cpf').addEventListener('input',function(e){let value=e.target.value.replace(/\D/g,'');if(value.length>11)value=value.slice(0,11);if(value.length>9){value=`${value.slice(0,3)}.${value.slice(3,6)}.${value.slice(6,9)}-${value.slice(9)}`}else if(value.length>6){value=`${value.slice(0,3)}.${value.slice(3,6)}.${value.slice(6)}`}else if(value.length>3){value=`${value.slice(0,3)}.${value.slice(3)}`}e.target.value=value});
        window.addEventListener('scroll',()=>{const nav=document.querySelector('nav');nav.style.background=window.scrollY>50?'rgba(10,10,10,0.98)':'rgba(10,10,10,0.95)'});
    </script>
</body>
</html>
