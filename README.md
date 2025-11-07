<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Krutik Vanjara - IoT & Cybersecurity Engineer</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
            line-height: 1.6;
            color: #2c3e50;
            background: #fafafa;
        }

        .container {
            max-width: 900px;
            margin: 0 auto;
            padding: 0 20px;
        }

        header {
            padding: 80px 0 60px;
            text-align: center;
            background: linear-gradient(135deg, #f5f7fa 0%, #ffffff 100%);
        }

        h1 {
            font-size: 2.5rem;
            font-weight: 600;
            margin-bottom: 10px;
            color: #1a1a1a;
        }

        .subtitle {
            font-size: 1.1rem;
            color: #5f6368;
            margin-bottom: 20px;
        }

        .contact-links {
            display: flex;
            gap: 20px;
            justify-content: center;
            flex-wrap: wrap;
            margin-top: 25px;
        }

        .contact-links a {
            color: #5f6368;
            text-decoration: none;
            font-size: 0.9rem;
            padding: 8px 16px;
            border-radius: 6px;
            transition: all 0.3s ease;
            border: 1px solid #e0e0e0;
        }

        .contact-links a:hover {
            background: #f0f0f0;
            color: #1a1a1a;
        }

        section {
            padding: 60px 0;
            border-bottom: 1px solid #e8e8e8;
        }

        section:last-child {
            border-bottom: none;
        }

        h2 {
            font-size: 1.8rem;
            margin-bottom: 30px;
            color: #1a1a1a;
            font-weight: 600;
        }

        .about-text {
            font-size: 1.05rem;
            color: #5f6368;
            max-width: 800px;
            margin: 0 auto;
            text-align: center;
        }

        .education-item, .project-item {
            margin-bottom: 40px;
            padding: 25px;
            background: white;
            border-radius: 8px;
            box-shadow: 0 1px 3px rgba(0,0,0,0.05);
            transition: box-shadow 0.3s ease;
        }

        .education-item:hover, .project-item:hover {
            box-shadow: 0 4px 12px rgba(0,0,0,0.08);
        }

        .education-item h3, .project-item h3 {
            font-size: 1.3rem;
            color: #1a1a1a;
            margin-bottom: 8px;
        }

        .meta {
            color: #5f6368;
            font-size: 0.9rem;
            margin-bottom: 12px;
        }

        .education-item ul, .project-item ul {
            list-style: none;
            margin-top: 12px;
        }

        .education-item li, .project-item li {
            padding-left: 20px;
            position: relative;
            margin-bottom: 8px;
            color: #5f6368;
        }

        .education-item li:before, .project-item li:before {
            content: "•";
            position: absolute;
            left: 0;
            color: #a0a0a0;
        }

        .skills-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
            margin-top: 30px;
        }

        .skill-category h3 {
            font-size: 1.1rem;
            margin-bottom: 15px;
            color: #1a1a1a;
        }

        .skill-tags {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
        }

        .skill-tag {
            padding: 6px 14px;
            background: #f5f5f5;
            border-radius: 20px;
            font-size: 0.85rem;
            color: #5f6368;
            border: 1px solid #e8e8e8;
        }

        .certifications {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            margin-top: 20px;
        }

        .cert-badge {
            padding: 10px 18px;
            background: white;
            border: 1px solid #e0e0e0;
            border-radius: 6px;
            font-size: 0.9rem;
            color: #5f6368;
        }

        footer {
            text-align: center;
            padding: 40px 0;
            color: #a0a0a0;
            font-size: 0.9rem;
        }

        @media (max-width: 768px) {
            h1 {
                font-size: 2rem;
            }

            h2 {
                font-size: 1.5rem;
            }

            section {
                padding: 40px 0;
            }

            .skills-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="container">
            <h1>Krutik Vanjara</h1>
            <p class="subtitle">IoT Security & TinyML Engineer</p>
            <p class="subtitle">Greater Paris Metropolitan Region, France</p>
            <div class="contact-links">
                <a href="tel:+33780826300">+33 7 80 82 63 00</a>
                <a href="mailto:krutik-pravinchandra.vanjara@edu.devinci.fr">Email</a>
                <a href="https://linkedin.com/in/krutik-vanjara" target="_blank">LinkedIn</a>
            </div>
        </div>
    </header>

    <section id="about">
        <div class="container">
            <h2>About</h2>
            <p class="about-text">
                I care about building secure and intelligent connected systems. I focus on IoT security and TinyML because I believe that secure and efficient connected systems can unlock new possibilities and improve lives. My background in physics and engineering allows me to approach challenges with a fresh perspective, combining theoretical knowledge with practical application.
            </p>
        </div>
    </section>

    <section id="education">
        <div class="container">
            <h2>Education</h2>
            
            <div class="education-item">
                <h3>Master of Engineering – IoT & Cybersecurity</h3>
                <p class="meta">ESILV – École Supérieure d'Ingénieurs Léonard de Vinci, Paris, France | 2024 – 2026</p>
                <ul>
                    <li>Cyber Resilience, EBIOS Risk Management</li>
                    <li>IoT Pentesting, IoT Security Architecture</li>
                </ul>
            </div>

            <div class="education-item">
                <h3>Master of Science – Physics & Electronics</h3>
                <p class="meta">St. Xavier's College, Ahmedabad, India | 2021 – 2023</p>
                <ul>
                    <li>Nanoscience, Instrumentation, Microcontrollers</li>
                </ul>
            </div>

            <div class="education-item">
                <h3>Bachelor of Science – Theoretical & Mathematical Physics</h3>
                <p class="meta">Uka Tarsadia University, Bardoli, Surat, India | 2018 – 2021</p>
                <ul>
                    <li>Analog & Digital Systems, Optics</li>
                </ul>
            </div>
        </div>
    </section>

    <section id="projects">
        <div class="container">
            <h2>Projects</h2>

            <div class="project-item">
                <h3>Network Security Analysis Tool</h3>
                <p class="meta">Blackfox Partners, Paris, France | Sep 2025 – Jan 2026</p>
                <ul>
                    <li>Developed network scanning tool for architecture mapping and vulnerability detection with user-friendly dashboards</li>
                    <li>Integrated automated reporting features for security assessment and compliance monitoring</li>
                </ul>
            </div>

            <div class="project-item">
                <h3>Cyberattack Detection with Machine Learning</h3>
                <p class="meta">ESILV, Paris, France | Sep 2024 – Jan 2025</p>
                <ul>
                    <li>Built Random Forest model (55% accuracy, 0.75 AUC-ROC) detecting phishing and DoS attacks from network data</li>
                    <li>Preprocessed data with categorical encoding and IP transformation; analyzed feature importance for threat detection</li>
                    <li>Implemented cross-validation techniques to optimize model performance and reduce false positives</li>
                </ul>
            </div>

            <div class="project-item">
                <h3>MicroEJ Smart Thermostat</h3>
                <p class="meta">ESILV, Paris, France | Oct 2024 – Apr 2025</p>
                <ul>
                    <li>Developed smart thermostat integrated with ThingsBoard via MQTT/CoAP; designed embedded runtime for network management</li>
                    <li>Implemented energy-efficient temperature control algorithms and remote monitoring functionality</li>
                </ul>
            </div>

            <div class="project-item">
                <h3>Magnetic Field Mapping & Visualization</h3>
                <p class="meta">St. Xavier's College, Ahmedabad, India | Jan 2023 – May 2023</p>
                <ul>
                    <li>Designed IoT system with Arduino and Hall Effect Sensor; developed Python script for serial communication and visualization</li>
                    <li>Created real-time magnetic field intensity maps with spatial resolution analysis and data logging capabilities</li>
                </ul>
            </div>
        </div>
    </section>

    <section id="skills">
        <div class="container">
            <h2>Skills</h2>
            <div class="skills-grid">
                <div class="skill-category">
                    <h3>Languages</h3>
                    <div class="skill-tags">
                        <span class="skill-tag">Python</span>
                        <span class="skill-tag">Rust</span>
                        <span class="skill-tag">C</span>
                    </div>
                </div>

                <div class="skill-category">
                    <h3>IoT & Embedded</h3>
                    <div class="skill-tags">
                        <span class="skill-tag">Arduino</span>
                        <span class="skill-tag">MicroEJ</span>
                        <span class="skill-tag">Raspberry Pi</span>
                        <span class="skill-tag">MQTT</span>
                        <span class="skill-tag">CoAP</span>
                        <span class="skill-tag">TCP/IP</span>
                    </div>
                </div>

                <div class="skill-category">
                    <h3>Machine Learning</h3>
                    <div class="skill-tags">
                        <span class="skill-tag">Scikit-learn</span>
                        <span class="skill-tag">Keras</span>
                        <span class="skill-tag">TensorFlow</span>
                    </div>
                </div>

                <div class="skill-category">
                    <h3>Cybersecurity</h3>
                    <div class="skill-tags">
                        <span class="skill-tag">STRIDE</span>
                        <span class="skill-tag">EBIOS</span>
                        <span class="skill-tag">OWASP</span>
                        <span class="skill-tag">IoT Pentesting</span>
                        <span class="skill-tag">Risk Assessment</span>
                    </div>
                </div>

                <div class="skill-category">
                    <h3>Tools & Platforms</h3>
                    <div class="skill-tags">
                        <span class="skill-tag">Git</span>
                        <span class="skill-tag">ThingsBoard</span>
                        <span class="skill-tag">CI/CD</span>
                        <span class="skill-tag">Linux</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="certifications">
        <div class="container">
            <h2>Certifications</h2>
            <div class="certifications">
                <span class="cert-badge">Agile Methodology</span>
                <span class="cert-badge">Prompt Engineering</span>
                <span class="cert-badge">Generative AI Fundamentals</span>
                <span class="cert-badge">MCP Fundamentals</span>
            </div>
        </div>
    </section>

    <section id="languages">
        <div class="container">
            <h2>Languages</h2>
            <div class="skill-tags">
                <span class="skill-tag">Gujarati (Native)</span>
                <span class="skill-tag">Hindi (Fluent)</span>
                <span class="skill-tag">English (Fluent)</span>
                <span class="skill-tag">French (Intermediate)</span>
            </div>
        </div>
    </section>

    <footer>
        <div class="container">
            <p>&copy; 2025 Krutik Vanjara. All rights reserved.</p>
        </div>
    </footer>
</body>
</html>
