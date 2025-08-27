# MakeProduct-News
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Startup vs Fintech vs Neobanco | Guía Completa</title>
    <meta name="description" content="Descubre las diferencias entre startup, fintech y neobanco. Guía completa con ejemplos y casos de uso.">
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap');
        
        body {
            font-family: 'Inter', sans-serif;
        }
        
        .smooth-scroll {
            scroll-behavior: smooth;
        }
        
        .card-hover {
            transition: all 0.3s ease;
        }
        
        .card-hover:hover {
            transform: translateY(-8px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
        }
        
        .gradient-bg {
            background: linear-gradient(135deg, #2E2E38 0%, #2A2A2A 100%);
        }
        
        .startup-gradient {
            background: linear-gradient(135deg, #FCE38A 0%, #FBD758 100%);
        }
        
        .fintech-gradient {
            background: linear-gradient(135deg, #2E2E38 0%, #2A2A2A 100%);
        }
        
        .neobanco-gradient {
            background: linear-gradient(135deg, #FBD758 0%, #FCE38A 100%);
        }
        
        .fade-in {
            animation: fadeIn 0.8s ease-in;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .navbar-fixed {
            position: fixed;
            top: 0;
            width: 100%;
            z-index: 1000;
            backdrop-filter: blur(10px);
            background: rgba(46, 46, 56, 0.9);
        }
        
        .section-padding {
            padding: 80px 0;
        }
        
        .hero-height {
            min-height: 100vh;
            display: flex;
            align-items: center;
        }
        
        .mobile-menu {
            display: none;
        }
        
        .mobile-menu.active {
            display: block;
        }
        
        @media (max-width: 768px) {
            .section-padding {
                padding: 60px 0;
            }
        }
    </style>
</head>
<body class="smooth-scroll">
    <!-- Navigation -->
    <nav class="navbar-fixed">
        <div class="container mx-auto px-6 py-4">
            <div class="flex items-center justify-between">
                <!-- Logo -->
                <div class="flex items-center space-x-3">
                    <div class="w-10 h-10 rounded-full flex items-center justify-center" style="background-color: #FCE38A;">
                        <svg class="w-6 h-6" style="color: #2A2A2A;" fill="currentColor" viewBox="0 0 24 24">
                            <path d="M12 2L2 7l10 5 10-5-10-5zM2 17l10 5 10-5M2 12l10 5 10-5"/>
                        </svg>
                    </div>
                    <span class="text-white font-bold text-xl">Tu Empresa</span>
                </div>
                
                <!-- Desktop Menu -->
                <div class="hidden md:flex items-center space-x-8">
                    <a href="#inicio" class="text-white hover:text-yellow-300 transition-colors">Inicio</a>
                    <a href="#conceptos" class="text-white hover:text-yellow-300 transition-colors">Conceptos</a>
                    <a href="#relaciones" class="text-white hover:text-yellow-300 transition-colors">Relaciones</a>
                    <a href="#ejemplos" class="text-white hover:text-yellow-300 transition-colors">Ejemplos</a>
                    <a href="#contacto" class="text-white hover:text-yellow-300 transition-colors">Contacto</a>
                </div>
                
                <!-- Mobile Menu Button -->
                <button class="md:hidden text-white" onclick="toggleMobileMenu()">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
                    </svg>
                </button>
            </div>
            
            <!-- Mobile Menu -->
            <div id="mobile-menu" class="mobile-menu md:hidden mt-4 pb-4">
                <a href="#inicio" class="block text-white py-2 hover:text-yellow-300">Inicio</a>
                <a href="#conceptos" class="block text-white py-2 hover:text-yellow-300">Conceptos</a>
                <a href="#relaciones" class="block text-white py-2 hover:text-yellow-300">Relaciones</a>
                <a href="#ejemplos" class="block text-white py-2 hover:text-yellow-300">Ejemplos</a>
                <a href="#contacto" class="block text-white py-2 hover:text-yellow-300">Contacto</a>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="inicio" class="gradient-bg text-white hero-height">
        <div class="container mx-auto px-6 text-center">
            <div class="max-w-4xl mx-auto">
                <h1 class="text-5xl md:text-7xl font-bold mb-6 fade-in">
                    Startup vs Fintech vs Neobanco
                </h1>
                <p class="text-xl md:text-2xl opacity-90 mb-8 fade-in">
                    Aunque a veces se usan como sinónimos, no son lo mismo. Te explicamos las diferencias y cómo se conectan entre sí.
                </p>
                <div class="flex flex-col sm:flex-row gap-4 justify-center fade-in">
                    <a href="#conceptos" class="px-8 py-4 rounded-full font-semibold transition-all duration-300 hover:transform hover:scale-105" style="background-color: #FCE38A; color: #2A2A2A;">
                        Explorar Conceptos
                    </a>
                    <a href="#ejemplos" class="px-8 py-4 border-2 border-white text-white rounded-full font-semibold hover:bg-white hover:text-gray-800 transition-all duration-300">
                        Ver Ejemplos
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- Conceptos Section -->
    <section id="conceptos" class="section-padding bg-gray-50">
        <div class="container mx-auto px-6">
            <div class="text-center mb-16">
                <h2 class="text-4xl md:text-5xl font-bold text-gray-800 mb-4">Los Tres Conceptos</h2>
                <p class="text-xl text-gray-600 max-w-3xl mx-auto">
                    Cada uno tiene características únicas que los distinguen en el ecosistema empresarial
                </p>
            </div>
            
            <div class="grid md:grid-cols-3 gap-8">
                <!-- Startup Card -->
                <div class="bg-white rounded-2xl shadow-lg p-8 card-hover">
                    <div class="startup-gradient w-16 h-16 rounded-full flex items-center justify-center mb-6">
                        <svg class="w-8 h-8 text-gray-800" fill="currentColor" viewBox="0 0 20 20">
                            <path d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z"/>
                        </svg>
                    </div>
                    <h3 class="text-2xl font-bold text-gray-800 mb-4">Startup</h3>
                    <div class="space-y-4">
                        <div style="background-color: #FDEFBC;" class="p-4 rounded-lg">
                            <h4 class="font-semibold mb-2" style="color: #2A2A2A;">Definición:</h4>
                            <p class="text-gray-700 text-sm">Empresa joven de base tecnológica que busca validar un modelo de negocio innovador, escalable y con alto potencial de crecimiento.</p>
                        </div>
                        <div>
                            <h4 class="font-semibold text-gray-800 mb-3">Características clave:</h4>
                            <ul class="space-y-2 text-sm text-gray-600">
                                <li class="flex items-start">
                                    <span style="color: #FBD758;" class="mr-2">•</span>
                                    Alta incertidumbre y riesgo
                                </li>
                                <li class="flex items-start">
                                    <span style="color: #FBD758;" class="mr-2">•</span>
                                    Financiación de ángeles inversionistas o VCs
                                </li>
                                <li class="flex items-start">
                                    <span style="color: #FBD758;" class="mr-2">•</span>
                                    Crecimiento rápido y escalable
                                </li>
                                <li class="flex items-start">
                                    <span style="color: #FBD758;" class="mr-2">•</span>
                                    Cualquier sector (salud, movilidad, educación)
                                </li>
                            </ul>
                        </div>
                    </div>
                </div>

                <!-- Fintech Card -->
                <div class="bg-white rounded-2xl shadow-lg p-8 card-hover">
                    <div class="fintech-gradient w-16 h-16 rounded-full flex items-center justify-center mb-6">
                        <svg class="w-8 h-8 text-white" fill="currentColor" viewBox="0 0 20 20">
                            <path d="M4 4a2 2 0 00-2 2v1h16V6a2 2 0 00-2-2H4zM18 9H2v5a2 2 0 002 2h12a2 2 0 002-2V9zM4 13a1 1 0 011-1h1a1 1 0 110 2H5a1 1 0 01-1-1zm5-1a1 1 0 100 2h1a1 1 0 100-2H9z"/>
                        </svg>
                    </div>
                    <h3 class="text-2xl font-bold text-gray-800 mb-4">Fintech</h3>
                    <div class="space-y-4">
                        <div style="background-color: #FDEFBC;" class="p-4 rounded-lg">
                            <h4 class="font-semibold mb-2" style="color: #2A2A2A;">Definición:</h4>
                            <p class="text-gray-700 text-sm">Startup o empresa que combina finanzas + tecnología para ofrecer servicios financieros más ágiles, digitales y centrados en el usuario.</p>
                        </div>
                        <div>
                            <h4 class="font-semibold text-gray-800 mb-3">Características clave:</h4>
                            <ul class="space-y-2 text-sm text-gray-600">
                                <li class="flex items-start">
                                    <span style="color: #2E2E38;" class="mr-2">•</span>
                                    Operan en pagos, préstamos, inversiones, seguros
                                </li>
                                <li class="flex items-start">
                                    <span style="color: #2E2E38;" class="mr-2">•</span>
                                    Resuelven fricciones del sistema financiero tradicional
                                </li>
                                <li class="flex items-start">
                                    <span style="color: #2E2E38;" class="mr-2">•</span>
                                    No todas son startups (hay fintech consolidadas)
                                </li>
                            </ul>
                        </div>
                    </div>
                </div>

                <!-- Neobanco Card -->
                <div class="bg-white rounded-2xl shadow-lg p-8 card-hover">
                    <div class="neobanco-gradient w-16 h-16 rounded-full flex items-center justify-center mb-6">
                        <svg class="w-8 h-8 text-gray-800" fill="currentColor" viewBox="0 0 20 20">
                            <path d="M3 4a1 1 0 011-1h12a1 1 0 011 1v2a1 1 0 01-1 1H4a1 1 0 01-1-1V4zM3 10a1 1 0 011-1h6a1 1 0 011 1v6a1 1 0 01-1 1H4a1 1 0 01-1-1v-6zM14 9a1 1 0 00-1 1v6a1 1 0 001 1h2a1 1 0 001-1v-6a1 1 0 00-1-1h-2z"/>
                        </svg>
                    </div>
                    <h3 class="text-2xl font-bold text-gray-800 mb-4">Neobanco</h3>
                    <div class="space-y-4">
                        <div style="background-color: #FDEFBC;" class="p-4 rounded-lg">
                            <h4 class="font-semibold mb-2" style="color: #2A2A2A;">Definición:</h4>
                            <p class="text-gray-700 text-sm">Tipo de fintech especializado en servicios bancarios digitales, sin oficinas físicas y con experiencia 100% móvil o web.</p>
                        </div>
                        <div>
                            <h4 class="font-semibold text-gray-800 mb-3">Características clave:</h4>
                            <ul class="space-y-2 text-sm text-gray-600">
                                <li class="flex items-start">
                                    <span style="color: #FBD758;" class="mr-2">•</span>
                                    Cuentas digitales, tarjetas, préstamos y pagos
                                </li>
                                <li class="flex items-start">
                                    <span style="color: #FBD758;" class="mr-2">•</span>
                                    Compiten con banca tradicional con procesos simples
                                </li>
                                <li class="flex items-start">
                                    <span style="color: #FBD758;" class="mr-2">•</span>
                                    Licencia propia o alianzas con bancos tradicionales
                                </li>
                            </ul>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Relaciones Section -->
    <section id="relaciones" class="section-padding bg-white">
        <div class="container mx-auto px-6">
            <div class="text-center mb-16">
                <h2 class="text-4xl md:text-5xl font-bold text-gray-800 mb-4">¿Cómo se Relacionan?</h2>
                <p class="text-xl text-gray-600 max-w-3xl mx-auto">
                    Entender las conexiones entre estos conceptos es clave para el ecosistema empresarial
                </p>
            </div>
            
            <div class="max-w-4xl mx-auto">
                <div class="flex flex-col md:flex-row items-center justify-center space-y-8 md:space-y-0 md:space-x-12">
                    <div class="text-center">
                        <div class="startup-gradient w-24 h-24 rounded-full flex items-center justify-center mx-auto mb-4">
                            <span style="color: #2A2A2A;" class="font-bold text-2xl">S</span>
                        </div>
                        <h3 class="font-bold text-xl text-gray-800 mb-2">Startup</h3>
                        <p class="text-gray-600">Concepto más amplio</p>
                    </div>
                    
                    <div class="hidden md:block">
                        <svg class="w-12 h-12" style="color: #FCE38A;" fill="currentColor" viewBox="0 0 20 20">
                            <path fill-rule="evenodd" d="M10.293 3.293a1 1 0 011.414 0l6 6a1 1 0 010 1.414l-6 6a1 1 0 01-1.414-1.414L14.586 11H3a1 1 0 110-2h11.586l-4.293-4.293a1 1 0 010-1.414z" clip-rule="evenodd"/>
                        </svg>
                    </div>
                    
                    <div class="text-center">
                        <div class="fintech-gradient w-24 h-24 rounded-full flex items-center justify-center mx-auto mb-4">
                            <span class="text-white font-bold text-2xl">F</span>
                        </div>
                        <h3 class="font-bold text-xl text-gray-800 mb-2">Fintech</h3>
                        <p class="text-gray-600">Startup + Finanzas</p>
                    </div>
                    
                    <div class="hidden md:block">
                        <svg class="w-12 h-12" style="color: #FCE38A;" fill="currentColor" viewBox="0 0 20 20">
                            <path fill-rule="evenodd" d="M10.293 3.293a1 1 0 011.414 0l6 6a1 1 0 010 1.414l-6 6a1 1 0 01-1.414-1.414L14.586 11H3a1 1 0 110-2h11.586l-4.293-4.293a1 1 0 010-1.414z" clip-rule="evenodd"/>
                        </svg>
                    </div>
                    
                    <div class="text-center">
                        <div class="neobanco-gradient w-24 h-24 rounded-full flex items-center justify-center mx-auto mb-4">
                            <span style="color: #2A2A2A;" class="font-bold text-2xl">N</span>
                        </div>
                        <h3 class="font-bold text-xl text-gray-800 mb-2">Neobanco</h3>
                        <p class="text-gray-600">Fintech + Banca Digital</p>
                    </div>
                </div>
                
                <div class="mt-12 text-center">
                    <div class="bg-gray-100 rounded-2xl p-8">
                        <h3 class="text-2xl font-bold text-gray-800 mb-4">Resumen Clave</h3>
                        <p class="text-lg text-gray-600 max-w-2xl mx-auto">
                            <strong>Todo neobanco es una fintech, y muchas fintech son startups.</strong> 
                            Pero no toda startup es fintech, ni toda fintech es neobanco.
                        </p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Ejemplos Section -->
    <section id="ejemplos" class="section-padding" style="background-color: #FDEFBC;">
        <div class="container mx-auto px-6">
            <div class="text-center mb-16">
                <h2 class="text-4xl md:text-5xl font-bold mb-4" style="color: #2A2A2A;">Ejemplos Reales</h2>
                <p class="text-xl text-gray-700 max-w-3xl mx-auto">
                    Casos prácticos para entender mejor cada concepto
                </p>
            </div>
            
            <div class="grid md:grid-cols-3 gap-8">
                <div class="bg-white rounded-2xl shadow-lg p-8 text-center card-hover">
                    <div class="startup-gradient w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-6">
                        <span style="color: #2A2A2A;" class="font-bold text-lg">R</span>
                    </div>
                    <h3 class="text-xl font-bold text-gray-800 mb-4">Rappi</h3>
                    <p class="text-gray-600 mb-4">Comenzó como startup en delivery y se expandió a otros servicios como pagos y fintech.</p>
                    <span class="inline-block px-4 py-2 rounded-full text-sm font-semibold" style="background-color: #FCE38A; color: #2A2A2A;">Startup → Fintech</span>
                </div>
                
                <div class="bg-white rounded-2xl shadow-lg p-8 text-center card-hover">
                    <div class="fintech-gradient w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-6">
                        <span class="text-white font-bold text-lg">S</span>
                    </div>
                    <h3 class="text-xl font-bold text-gray-800 mb-4">Stripe</h3>
                    <p class="text-gray-600 mb-4">Fintech consolidada que ofrece infraestructura de pagos digitales a nivel global.</p>
                    <span class="inline-block px-4 py-2 rounded-full text-sm font-semibold text-white" style="background-color: #2E2E38;">Fintech Consolidada</span>
                </div>
                
                <div class="bg-white rounded-2xl shadow-lg p-8 text-center card-hover">
                    <div class="neobanco-gradient w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-6">
                        <span style="color: #2A2A2A;" class="font-bold text-lg">N</span>
                    </div>
                    <h3 class="text-xl font-bold text-gray-800 mb-4">Nubank</h3>
                    <p class="text-gray-600 mb-4">Neobanco líder en Brasil con servicios bancarios 100% digitales y sin oficinas físicas.</p>
                    <span class="inline-block px-4 py-2 rounded-full text-sm font-semibold" style="background-color: #FBD758; color: #2A2A2A;">Neobanco</span>
                </div>
            </div>
            
            <!-- Interactive Quiz -->
            <div class="mt-16">
                <div style="background: linear-gradient(135deg, #2E2E38 0%, #2A2A2A 100%);" class="rounded-2xl shadow-lg p-8 text-white">
                    <h3 class="text-3xl font-bold text-center mb-8">¿Entendiste las Diferencias?</h3>
                    <div class="grid md:grid-cols-3 gap-6">
                        <button onclick="showAnswer('startup')" style="background-color: rgba(252, 227, 138, 0.2);" class="hover:bg-opacity-30 rounded-lg p-6 transition-all duration-300 text-left">
                            <h4 class="font-semibold mb-2">¿Qué es Rappi?</h4>
                            <p class="text-sm opacity-90">Haz clic para ver la respuesta</p>
                        </button>
                        <button onclick="showAnswer('fintech')" style="background-color: rgba(252, 227, 138, 0.2);" class="hover:bg-opacity-30 rounded-lg p-6 transition-all duration-300 text-left">
                            <h4 class="font-semibold mb-2">¿Qué es Stripe?</h4>
                            <p class="text-sm opacity-90">Haz clic para ver la respuesta</p>
                        </button>
                        <button onclick="showAnswer('neobanco')" style="background-color: rgba(252, 227, 138, 0.2);" class="hover:bg-opacity-30 rounded-lg p-6 transition-all duration-300 text-left">
                            <h4 class="font-semibold mb-2">¿Qué es Nubank?</h4>
                            <p class="text-sm opacity-90">Haz clic para ver la respuesta</p>
                        </button>
                    </div>
                    
                    <div id="answer-display" style="background-color: rgba(252, 227, 138, 0.2);" class="mt-8 rounded-lg p-6 hidden">
                        <div id="answer-content"></div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contacto" class="section-padding gradient-bg text-white">
        <div class="container mx-auto px-6 text-center">
            <div class="max-w-3xl mx-auto">
                <h2 class="text-4xl md:text-5xl font-bold mb-6">¿Tienes Más Preguntas?</h2>
                <p class="text-xl opacity-90 mb-8">
                    Estamos aquí para ayudarte a entender mejor el ecosistema empresarial y tecnológico
                </p>
                <div class="flex flex-col sm:flex-row gap-4 justify-center">
                    <a href="mailto:contacto@tuempresa.com" class="px-8 py-4 rounded-full font-semibold transition-all duration-300 hover:transform hover:scale-105" style="background-color: #FCE38A; color: #2A2A2A;">
                        Contáctanos
                    </a>
                    <a href="#inicio" class="px-8 py-4 border-2 border-white text-white rounded-full font-semibold hover:bg-white hover:text-gray-800 transition-all duration-300">
                        Volver al Inicio
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-800 text-white py-12">
        <div class="container mx-auto px-6">
            <div class="grid md:grid-cols-4 gap-8">
                <div>
                    <div class="flex items-center space-x-3 mb-4">
                        <div class="w-8 h-8 rounded-full flex items-center justify-center" style="background-color: #FCE38A;">
                            <svg class="w-4 h-4" style="color: #2A2A2A;" fill="currentColor" viewBox="0 0 24 24">
                                <path d="M12 2L2 7l10 5 10-5-10-5zM2 17l10 5 10-5M2 12l10 5 10-5"/>
                            </svg>
                        </div>
                        <span class="font-bold">Tu Empresa</span>
                    </div>
                    <p class="text-gray-400 text-sm">
                        Expertos en explicar conceptos empresariales y tecnológicos de manera clara y accesible.
                    </p>
                </div>
                
                <div>
                    <h3 class="font-semibold mb-4">Navegación</h3>
                    <ul class="space-y-2 text-sm text-gray-400">
                        <li><a href="#inicio" class="hover:text-white transition-colors">Inicio</a></li>
                        <li><a href="#conceptos" class="hover:text-white transition-colors">Conceptos</a></li>
                        <li><a href="#relaciones" class="hover:text-white transition-colors">Relaciones</a></li>
                        <li><a href="#ejemplos" class="hover:text-white transition-colors">Ejemplos</a></li>
                    </ul>
                </div>
                
                <div>
                    <h3 class="font-semibold mb-4">Recursos</h3>
                    <ul class="space-y-2 text-sm text-gray-400">
                        <li><a href="#" class="hover:text-white transition-colors">Blog</a></li>
                        <li><a href="#" class="hover:text-white transition-colors">Guías</a></li>
                        <li><a href="#" class="hover:text-white transition-colors">Casos de Estudio</a></li>
                        <li><a href="#" class="hover:text-white transition-colors">Newsletter</a></li>
                    </ul>
                </div>
                
                <div>
                    <h3 class="font-semibold mb-4">Contacto</h3>
                    <ul class="space-y-2 text-sm text-gray-400">
                        <li>contacto@tuempresa.com</li>
                        <li>+1 (555) 123-4567</li>
                        <li>Ciudad, País</li>
                    </ul>
                </div>
            </div>
            
            <div class="border-t border-gray-700 mt-8 pt-8 text-center text-sm text-gray-400">
                <p>&copy; 2024 Tu Empresa. Todos los derechos reservados.</p>
            </div>
        </div>
    </footer>

    <script>
        function toggleMobileMenu() {
            const mobileMenu = document.getElementById('mobile-menu');
            mobileMenu.classList.toggle('active');
        }

        function showAnswer(type) {
            const answerDisplay = document.getElementById('answer-display');
            const answerContent = document.getElementById('answer-content');
            
            const answers = {
                startup: {
                    title: 'Rappi es una Startup',
                    content: 'Comenzó como una empresa joven de base tecnológica en el sector de delivery, con alto potencial de crecimiento y financiación de inversionistas. Luego se expandió a otros servicios.'
                },
                fintech: {
                    title: 'Stripe es una Fintech',
                    content: 'Combina finanzas + tecnología para ofrecer servicios de pagos digitales de forma más ágil y centrada en el usuario, resolviendo fricciones del sistema financiero tradicional.'
                },
                neobanco: {
                    title: 'Nubank es un Neobanco',
                    content: 'Es una fintech especializada en servicios bancarios digitales, sin oficinas físicas, que ofrece cuentas digitales, tarjetas y préstamos con experiencia 100% móvil.'
                }
            };
            
            const answer = answers[type];
            answerContent.innerHTML = `
                <h4 class="font-bold text-lg mb-2">${answer.title}</h4>
                <p>${answer.content}</p>
            `;
            
            answerDisplay.classList.remove('hidden');
            answerDisplay.scrollIntoView({ behavior: 'smooth' });
        }

        // Smooth scrolling for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
                
                // Close mobile menu if open
                const mobileMenu = document.getElementById('mobile-menu');
                mobileMenu.classList.remove('active');
            });
        });

        // Add scroll animations
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.opacity = '1';
                    entry.target.style.transform = 'translateY(0)';
                }
            });
        }, observerOptions);

        document.querySelectorAll('.card-hover').forEach(card => {
            card.style.opacity = '0';
            card.style.transform = 'translateY(20px)';
            card.style.transition = 'opacity 0.6s ease, transform 0.6s ease';
            observer.observe(card);
        });
    </script>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'975e82470097db3f',t:'MTc1NjMyODUzNi4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
