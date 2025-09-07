<template>
    <div>
        <nav class="navbar navbar-expand-lg bg-body-tertiary border-bottom mb-4">
        <div class="container">
            <a class="navbar-brand" href="#" @click.prevent="go('home')"><i class="fas fa-laptop"></i>Tecno Chile</a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#nav">
            <span class="navbar-toggler-icon"></span>
            </button>
            <div id="nav" class="collapse navbar-collapse">
            <ul class="navbar-nav me-auto">
                <li class="nav-item"><a class="nav-link" href="#" @click.prevent="go('home')">Home</a></li>
                <li class="nav-item">
                <a class="nav-link" href="#" @click.prevent="go('cart')">Carrito ({{ cartCount }})</a>
                </li>
            </ul>
            <div class="d-flex align-items-center gap-2">
                <span v-if="state.user">Hola, {{ state.user.name || state.user.email }}</span>
                <a v-if="!state.user" class="btn btn-outline-primary btn-sm" href="#" @click.prevent="go('login')">Iniciar sesión</a>
                <button v-else class="btn btn-outline-secondary btn-sm" @click="logout">Cerrar sesión</button>
            </div>
            </div>
        </div>
        </nav>

        <main class="pb-5">
        <section>
            <div id="techCarousel" class="carousel slide hero-carousel" data-bs-ride="carousel" data-bs-interval="5000">
                <!-- Indicadores -->
                <div class="carousel-indicators">
                    <button type="button" data-bs-target="#techCarousel" data-bs-slide-to="0" class="active"></button>
                    <button type="button" data-bs-target="#techCarousel" data-bs-slide-to="1"></button>
                    <button type="button" data-bs-target="#techCarousel" data-bs-slide-to="2"></button>
                </div>

                <!-- Slides -->
                <div class="carousel-inner">
                    <!-- Slide 1: iPhone -->
                    <div class="carousel-item active slide-1">
                        <div class="carousel-overlay"></div>
                        <div class="floating-elements">
                            <i class="fas fa-mobile-alt floating-icon"></i>
                            <i class="fas fa-wifi floating-icon"></i>
                            <i class="fas fa-camera floating-icon"></i>
                            <i class="fas fa-bolt floating-icon"></i>
                        </div>
                        <div class="carousel-content">
                            <div class="container">
                                <h1 class="hero-title">iPhone 15 Pro</h1>
                                <p class="hero-subtitle">Revoluciona tu experiencia móvil</p>
                                <p class="hero-description">
                                    Descubre el poder del chip A17 Pro, sistema de cámaras profesional y diseño en titanio.
                                    La innovación en tus manos con tecnología de vanguardia.
                                </p>
                                
                                <div class="product-features">
                                    <div class="feature-item">
                                        <div class="feature-icon">
                                            <i class="fas fa-microchip"></i>
                                        </div>
                                        <div class="feature-text">Chip A17 Pro</div>
                                    </div>
                                    <div class="feature-item">
                                        <div class="feature-icon">
                                            <i class="fas fa-camera"></i>
                                        </div>
                                        <div class="feature-text">Cámara 48MP</div>
                                    </div>
                                    <div class="feature-item">
                                        <div class="feature-icon">
                                            <i class="fas fa-battery-full"></i>
                                        </div>
                                        <div class="feature-text">Batería 29h</div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Slide 2: iPad -->
                    <div class="carousel-item slide-2">
                        <div class="carousel-overlay"></div>
                        <div class="floating-elements">
                            <i class="fas fa-tablet-alt floating-icon"></i>
                            <i class="fas fa-pencil-alt floating-icon"></i>
                            <i class="fas fa-palette floating-icon"></i>
                            <i class="fas fa-magic floating-icon"></i>
                        </div>
                        <div class="carousel-content">
                            <div class="container">
                                <h1 class="hero-title">iPad Pro</h1>
                                <p class="hero-subtitle">Productividad sin límites</p>
                                <p class="hero-description">
                                    Experimenta el rendimiento extremo del chip M2, pantalla Liquid Retina XDR y compatibilidad 
                                    total con Apple Pencil para crear, diseñar y trabajar como nunca antes.
                                </p>                        
                                
                                <div class="product-features">
                                    <div class="feature-item">
                                        <div class="feature-icon">
                                            <i class="fas fa-desktop"></i>
                                        </div>
                                        <div class="feature-text">Pantalla 12.9"</div>
                                    </div>
                                    <div class="feature-item">
                                        <div class="feature-icon">
                                            <i class="fas fa-pen"></i>
                                        </div>
                                        <div class="feature-text">Apple Pencil</div>
                                    </div>
                                    <div class="feature-item">
                                        <div class="feature-icon">
                                            <i class="fas fa-cloud"></i>
                                        </div>
                                        <div class="feature-text">5G + WiFi 6E</div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Slide 3: Tablets Android -->
                    <div class="carousel-item slide-3">
                        <div class="carousel-overlay"></div>
                        <div class="floating-elements">
                            <i class="fab fa-android floating-icon"></i>
                            <i class="fas fa-gamepad floating-icon"></i>
                            <i class="fas fa-video floating-icon"></i>
                            <i class="fas fa-book-open floating-icon"></i>
                        </div>
                        <div class="carousel-content">
                            <div class="container">
                                <h1 class="hero-title">Tablets Premium</h1>
                                <p class="hero-subtitle">Entretenimiento y versatilidad</p>
                                <p class="hero-description">
                                    Descubre nuestra selección de tablets Android de alta gama. Samsung Galaxy Tab, 
                                    Lenovo Tab y más opciones perfectas para entretenimiento, trabajo y creatividad.
                                </p>
                                <button class="btn btn-modern btn-primary me-3">Ver Tablets</button>
                                <button class="btn btn-modern btn-tech">Comparar Modelos</button>
                                
                                <div class="product-features">
                                    <div class="feature-item">
                                        <div class="feature-icon">
                                            <i class="fas fa-play"></i>
                                        </div>
                                        <div class="feature-text">4K HDR</div>
                                    </div>
                                    <div class="feature-item">
                                        <div class="feature-icon">
                                            <i class="fas fa-memory"></i>
                                        </div>
                                        <div class="feature-text">12GB RAM</div>
                                    </div>
                                    <div class="feature-item">
                                        <div class="feature-icon">
                                            <i class="fas fa-expand-arrows-alt"></i>
                                        </div>
                                        <div class="feature-text">Pantalla 11"</div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Controles -->
                <button class="carousel-control-prev" type="button" data-bs-target="#techCarousel" data-bs-slide="prev">
                    <span class="carousel-control-prev-icon"></span>
                    <span class="visually-hidden">Anterior</span>
                </button>
                <button class="carousel-control-next" type="button" data-bs-target="#techCarousel" data-bs-slide="next">
                    <span class="carousel-control-next-icon"></span>
                    <span class="visually-hidden">Siguiente</span>
                </button>
            </div>
        </section>
        <section class="container" v-if="state.view === 'home'">
            <h1 class="h4 mb-3 text-center">Productos</h1>
            <SearchBox v-model="state.search" placeholder="Buscar por nombre..." class="mb-3" />
            <ProductList />
        </section>

        <section class="container" v-else-if="state.view === 'cart'">
            <h1 class="h4 mb-3">Carrito</h1>
            <CartTable />
        </section>

        <section class="container" v-else-if="state.view === 'login'">
            <div class="row justify-content-center">
            <div class="col-md-6 col-lg-5">
                <LoginForm />
            </div>
            </div>
        </section>
        </main>

        <footer class="footer" id="contacto">
            <div class="container">
                <div class="row text-center">
                    <div class="col-md-4 mb-4">
                        <h5><i class="fas fa-laptop me-3"></i>Tecno Chile</h5>
                        <p>Tu tienda de confianza para productos tecnológicos de calidad.</p>
                    </div>
                    <div class="col-md-4 mb-4">
                        <h5>Contacto</h5>
                        <p><i class="fas fa-envelope me-2"></i> info@tecnochile.cl</p>
                        <p><i class="fas fa-phone me-2"></i> +56 9 2222 1111</p>
                        <p><i class="fas fa-map-marker-alt me-2"></i> Santiago, Chile</p>
                    </div>
                    <div class="col-md-4 mb-4">
                        <h5>Síguenos</h5>
                        <div class="social-icons">
                            <a href="https://www.facebook.com/" target="_blank" data-bs-toggle="tooltip" title="Facebook">
                                <i class="fab fa-facebook"></i>
                            </a>
                            <a href="https://x.com/" target="_blank" data-bs-toggle="tooltip" title="Twitter">
                                <i class="fab fa-twitter"></i>
                            </a>
                            <a href="https://www.instagram.com/" target="_blank" data-bs-toggle="tooltip" title="Instagram">
                                <i class="fab fa-instagram"></i>
                            </a>
                            <a href="https://www.linkedin.com/" target="_blank" data-bs-toggle="tooltip" title="LinkedIn">
                                <i class="fab fa-linkedin"></i>
                            </a>
                        </div>
                    </div>
                </div>
                <hr>
                <div class="text-center">
                    <p>© 2025 Tecno Chile. Todos los derechos reservados.</p>
                </div>
            </div>
        </footer>

    </div>
</template>

<script setup>
import { computed } from 'vue'
import { state, actions } from './state'
import SearchBox from './components/SearchBox.vue'
import ProductList from './components/ProductList.vue'
import CartTable from './components/CartTable.vue'
import LoginForm from './components/LoginForm.vue'

const cartCount = computed(() => state.items.reduce((a, it) => a + it.qty, 0))
const go = actions.go
const logout = actions.logout
</script>

<style scoped>
/* ==================== CARRUSEL ==================== */
:root {
    --primary-gradient: linear-gradient(135deg, #ff6b6b 0%, #ee5a52 100%);
    --secondary-gradient: linear-gradient(135deg, #4ecdc4 0%, #44a08d 100%);
    --tech-gradient: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
    --neon-blue: #00d4ff;
    --neon-pink: #ff0080;
    --neon-green: #00ff88;
}

.hero-carousel {
    height: 80vh;
    min-height: 500px;
    max-height: 700px;
    position: relative;
    overflow: hidden;
    margin-bottom: 3rem;
}

.carousel-item {
    height: 80vh;
    min-height: 500px;
    max-height: 700px;
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
    position: relative;
}

.carousel-overlay {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: linear-gradient(135deg, rgba(0, 123, 255, 0.8), rgba(0, 86, 179, 0.9));
    z-index: 1;
}

.carousel-content {
    position: relative;
    z-index: 2;
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    color: white;
    padding: 3rem 2rem;
    margin: 0 2rem;
    background: rgba(0,0,0,0.1);
    border-radius: 15px;
    backdrop-filter: blur(5px);
}

.slide-1 {
    background-image: url('https://images.unsplash.com/photo-1512054502232-10a0a035d0cc?ixlib=rb-4.0.3&auto=format&fit=crop&w=2070&q=80');
}

.slide-1 .carousel-overlay {
    background: linear-gradient(135deg, rgba(0, 123, 255, 0.85), rgba(13, 110, 253, 0.9));
}

.slide-2 {
    background-image: url('https://images.unsplash.com/photo-1544244015-0df4b3ffc6b0?ixlib=rb-4.0.3&auto=format&fit=crop&w=2070&q=80');
}

.slide-2 .carousel-overlay {
    background: linear-gradient(135deg, rgba(13, 110, 253, 0.8), rgba(0, 123, 255, 0.9));
}

.slide-3 {
    background-image: url('https://images.unsplash.com/photo-1611532736597-de2d4265fba3?ixlib=rb-4.0.3&auto=format&fit=crop&w=2070&q=80');
}

.slide-3 .carousel-overlay {
    background: linear-gradient(135deg, rgba(0, 86, 179, 0.85), rgba(0, 123, 255, 0.8));
}

.hero-title {
    font-size: 3rem;
    font-weight: 800;
    margin-bottom: 1.5rem;
    background: linear-gradient(45deg, #fff, #ffff00, #00ffff, #ff00ff);
    background-size: 400% 400%;
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    text-shadow: 0 0 30px rgba(255,255,255,0.5);
    animation: rainbowText 3s ease-in-out infinite, slideInDown 1s ease-out, glow 2s ease-in-out infinite alternate;
}

@keyframes rainbowText {
    0% { background-position: 0% 50%; }
    50% { background-position: 100% 50%; }
    100% { background-position: 0% 50%; }
}

@keyframes glow {
    from { text-shadow: 0 0 20px rgba(255,255,255,0.5), 0 0 30px rgba(255,255,255,0.4), 0 0 40px rgba(255,255,255,0.3); }
    to { text-shadow: 0 0 30px rgba(255,255,255,0.8), 0 0 40px rgba(255,255,255,0.6), 0 0 50px rgba(255,255,255,0.4); }
}

.hero-subtitle {
    font-size: 1.3rem;
    font-weight: 300;
    margin-bottom: 1.5rem;
    opacity: 0.9;
    animation: slideInUp 1s ease-out 0.3s both;
}

.hero-description {
    font-size: 1rem;
    margin-bottom: 2rem;
    max-width: 600px;
    margin-left: auto;
    margin-right: auto;
    line-height: 1.6;
    animation: fadeIn 1s ease-out 0.6s both;
}

.product-features {
    display: flex;
    justify-content: center;
    gap: 2rem;
    margin-top: 1.5rem;
    animation: fadeIn 1s ease-out 1.2s both;
}

.feature-item {
    text-align: center;
    color: rgba(255,255,255,0.9);
}

.feature-icon {
    font-size: 2rem;
    margin-bottom: 0.5rem;
    color: #fff;
}

.feature-text {
    font-size: 0.9rem;
    font-weight: 500;
}

/* Controles del carrusel */
.carousel-indicators {
    bottom: 20px;
    z-index: 15 !important;
}

.carousel-indicators button {
    width: 12px;
    height: 12px;
    border-radius: 50%;
    border: 2px solid rgba(255,255,255,0.5);
    background: transparent;
    margin: 0 6px;
    transition: all 0.3s ease;
    cursor: pointer;
    z-index: 15;
    opacity: 0.7 !important;
}

.carousel-indicators button.active {
    background: white;
    border-color: white;
    transform: scale(1.2);
    opacity: 1 !important;
}

.carousel-control-prev,
.carousel-control-next {
    width: 60px;
    height: 60px;
    top: 50%;
    transform: translateY(-50%);
    background: rgba(255,255,255,0.15);
    border-radius: 50%;
    backdrop-filter: blur(10px);
    border: 2px solid rgba(255,255,255,0.3);
    transition: all 0.3s ease;
    z-index: 15 !important;
    cursor: pointer;
    opacity: 1 !important;
}

.carousel-control-prev:hover,
.carousel-control-next:hover {
    background: rgba(255,255,255,0.3);
    transform: translateY(-50%) scale(1.1);
    border-color: rgba(255,255,255,0.5);
    opacity: 1 !important;
}

.carousel-control-prev:focus,
.carousel-control-next:focus {
    background: rgba(255,255,255,0.25);
    outline: none;
    box-shadow: 0 0 0 3px rgba(255,255,255,0.3);
}

.carousel-control-prev {
    left: 20px;
}

.carousel-control-next {
    right: 20px;
}

.carousel-control-prev-icon,
.carousel-control-next-icon {
    width: 24px;
    height: 24px;
    background-size: 100%, 100%;
    filter: invert(1);
}

/* Botones modernos */
.btn-modern {
    padding: 12px 30px;
    border-radius: 50px;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 1px;
    transition: all 0.3s ease;
    border: 2px solid transparent;
    position: relative;
    overflow: hidden;
    z-index: 1;
}

.btn-modern::before {
    content: '';
    position: absolute;
    top: 0;
    left: -100%;
    width: 100%;
    height: 100%;
    background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
    transition: left 0.5s;
    z-index: -1;
}

.btn-modern:hover::before {
    left: 100%;
}

.btn-primary.btn-modern {
    background: var(--primary-gradient);
    color: white;
    box-shadow: 0 8px 25px rgba(0,0,0,0.3), 0 0 20px rgba(255,255,255,0.1);
}

.btn-tech.btn-modern {
    background: var(--tech-gradient);
    color: white;
    box-shadow: 0 8px 25px rgba(0,0,0,0.3), 0 0 20px rgba(255,255,255,0.1);
}

/* Animaciones */
@keyframes slideInDown {
    from {
        opacity: 0;
        transform: translateY(-50px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

@keyframes slideInUp {
    from {
        opacity: 0;
        transform: translateY(50px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

@keyframes fadeIn {
    from {
        opacity: 0;
    }
    to {
        opacity: 1;
    }
}

.floating-elements {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    z-index: 1;
    pointer-events: none;
}

.floating-icon {
    position: absolute;
    color: rgba(255,255,255,0.2);
    font-size: 3rem;
    opacity: 0.6;
    animation: float 4s ease-in-out infinite, neonGlow 3s ease-in-out infinite alternate;
}

@keyframes neonGlow {
    0% { 
        color: rgba(255,255,255,0.2);
        text-shadow: 0 0 10px rgba(255,255,255,0.2);
    }
    100% { 
        color: rgba(0,212,255,0.6);
        text-shadow: 0 0 20px rgba(0,212,255,0.6), 0 0 30px rgba(0,212,255,0.4), 0 0 40px rgba(0,212,255,0.2);
    }
}

.floating-icon:nth-child(1) { top: 20%; left: 10%; animation-delay: 0s; }
.floating-icon:nth-child(2) { top: 60%; right: 15%; animation-delay: 2s; }
.floating-icon:nth-child(3) { bottom: 30%; left: 20%; animation-delay: 4s; }
.floating-icon:nth-child(4) { top: 40%; right: 25%; animation-delay: 1s; }

@keyframes float {
    0%, 100% { transform: translateY(0px); }
    50% { transform: translateY(-15px); }
}

/* ==================== FOOTER ==================== */
.footer {
    background-color: #343a40;
    color: white;
    padding: 40px 0;
}

.footer h5 {
    color: #fff;
    font-weight: bold;
}

.footer p {
    margin: 0;
}

.social-icons {
    display: flex;
    justify-content: center;
    gap: 10px;
}

.social-icons a {
    color: white;
    font-size: 1.5em;
    margin: 0 10px;
    transition: color 0.3s ease;
}

.social-icons a:hover {
    color: #667eea;
}
</style>