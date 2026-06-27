<template>
  <div class="app-contenedor">
    
    <div class="selector-disenos" v-if="!cargando">
      <button :class="{ activo: temaActual === 1 }" @click="temaActual = 1">Diseño 1 (Crema/Círculos)</button>
      <button :class="{ activo: temaActual === 2 }" @click="temaActual = 2">Diseño 2 (Elegante/Columnas)</button>
      <button :class="{ activo: temaActual === 3 }" @click="temaActual = 3">Diseño 3 (Oscuro/Pizarra)</button>
    </div>

    <div v-if="cargando" class="mensaje">Cargando el delicioso menú... ⏳ jsjs</div>
    <div v-else-if="error" class="mensaje error">{{ error }} aaaa</div>

    <div v-else-if="negocioData" class="carta-wrapper">

      <div v-if="temaActual === 1" class="tema-1">
        <div class="t1-col-texto">
          <h1 class="t1-titulo">MENÚ</h1>
          <p class="t1-subtitulo">Disfruta de la Mejor<br>Gastronomía Local en<br><strong>{{ negocioData.name }}</strong></p>

          <div class="t1-categoria">Entradas / Principales</div>
          <ul class="t1-lista">
            <li v-for="platillo in menuMitad1" :key="platillo.id">
              <span>• {{ platillo.name }}</span>
              <strong>S/ {{ platillo.price }}</strong>
            </li>
          </ul>

          <div class="t1-categoria">Platos de Fondo</div>
          <ul class="t1-lista">
            <li v-for="platillo in menuMitad2" :key="platillo.id">
              <span>• {{ platillo.name }}</span>
              <strong>S/ {{ platillo.price }}</strong>
            </li>
          </ul>
        </div>

        <div class="t1-col-imagenes">
          <div class="t1-precio-badge">
            <small>Menú desde</small>
            <span>S/ 12</span>
          </div>
          <div class="t1-circulo img-plato-1"></div>
          <div class="t1-circulo img-plato-2"></div>
          <div class="t1-circulo img-plato-3"></div>
        </div>
      </div>

      <div v-if="temaActual === 2" class="tema-2">
        <div class="t2-textos">
          <h1 class="t2-titulo">MENU</h1>
          <p class="t2-subtitulo">{{ negocioData.name }} Restaurant</p>

          <div class="t2-columnas">
            <div class="t2-col">
              <h2 class="t2-cat-titulo">MAIN COURSE</h2>
              <ul class="t2-lista">
                <li v-for="platillo in menuMitad1" :key="platillo.id">
                  <span class="t2-nombre">{{ platillo.name }}</span>
                  <span class="t2-puntos"></span>
                  <span class="t2-precio">S/ {{ platillo.price }}</span>
                </li>
              </ul>
            </div>

            <div class="t2-col">
              <h2 class="t2-cat-titulo">APPETIZER</h2>
              <ul class="t2-lista">
                <li v-for="platillo in menuMitad2" :key="platillo.id">
                  <span class="t2-nombre">{{ platillo.name }}</span>
                  <span class="t2-puntos"></span>
                  <span class="t2-precio">S/ {{ platillo.price }}</span>
                </li>
              </ul>
            </div>
          </div>
        </div>
        <div class="t2-img-inferior img-plato-2"></div>
      </div>

      <div v-if="temaActual === 3" class="tema-3">
        
        <div class="t3-header">
          <div class="t3-logo">🍔<br>TU LOGO</div>
          <h1 class="t3-titulo">Nuestro<br><span>MENU</span></h1>
        </div>

        <div class="t3-cuerpo">
          <div class="t3-col-texto">
            <h2 class="t3-categoria">Platos Principales</h2>
            <ul class="t3-lista">
              <li v-for="platillo in menuMitad1" :key="platillo.id">
                <span class="t3-nombre">{{ platillo.name }}</span>
                <span class="t3-precio">S/ {{ platillo.price }}</span>
              </li>
            </ul>

            <h2 class="t3-categoria">Más Delicias</h2>
            <ul class="t3-lista">
              <li v-for="platillo in menuMitad2" :key="platillo.id">
                <span class="t3-nombre">{{ platillo.name }}</span>
                <span class="t3-precio">S/ {{ platillo.price }}</span>
              </li>
            </ul>
          </div>

          <div class="t3-col-imagenes">
            <div class="t3-circulo img-plato-1"></div>
            <div class="t3-circulo img-plato-2"></div>
            <div class="t3-circulo img-plato-3"></div>
          </div>
        </div>

        <div class="t3-footer">
          <div class="t3-footer-box">
            <small>DOMICILIO:</small>
            <strong>(55) 1234-5678</strong>
          </div>
          <div class="t3-footer-box">
            <small>VISÍTANOS:</small>
            <strong>{{ negocioData.address }}</strong>
          </div>
        </div>

      </div>

    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue';

const negocioData = ref(null);
const cargando = ref(true);
const error = ref(null);
const temaActual = ref(1); 

const menuMitad1 = computed(() => {
  if (!negocioData.value) return [];
  const mitad = Math.ceil(negocioData.value.menus.length / 2);
  return negocioData.value.menus.slice(0, mitad);
});

const menuMitad2 = computed(() => {
  if (!negocioData.value) return [];
  const mitad = Math.ceil(negocioData.value.menus.length / 2);
  return negocioData.value.menus.slice(mitad);
});

const obtenerMenu = async () => {
  try {
    const urlParams = new URLSearchParams(window.location.search);
    let nombreNegocio = urlParams.get('negocio') || 'CookMaster Central';
    nombreNegocio = decodeURIComponent(nombreNegocio);

    const respuesta = await fetch('https://cookmaster-1.onrender.com/api/businesses/');
    if (!respuesta.ok) throw new Error('Error conectando a la API');
    
    const datos = await respuesta.json();
    const negocioEncontrado = datos.find(
      (n) => n.name.toLowerCase() === nombreNegocio.toLowerCase()
    );

    if (negocioEncontrado) {
      negocioData.value = negocioEncontrado;
    } else {
      error.value = `No encontramos el restaurante "${nombreNegocio}".`;
    }
  } catch (err) {
    console.error(err);
    error.value = 'Hubo un error cargando los datos.';
  } finally {
    cargando.value = false;
  }
};

onMounted(() => {
  obtenerMenu();
});
</script>

<style scoped>
/* ================== IMÁGENES ACTUALIZADAS ================== */
.img-plato-1 { 
    background-image: url('https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcT9Ywnv8YfV8mH2WQR7-BhKW4BNo1Pos7VJLwbiEmvJu_260e53vCAAfyLlbGPIh4px_NDM_J-yQeXDXsyQ-evM0BF1mGmORTq5ITKTJg&s=10'); 
    background-size: cover; 
    background-position: center;
}

.img-plato-2 { 
    background-image: url('https://img.youtube.com/vi/ErRIA_Owc58/hqdefault.jpg'); 
    background-size: cover; 
    background-position: center;
}

.img-plato-3 { 
    background-image: url('https://recetas.comohacer.cl/wp-content/uploads/2023/03/aji-de-gallina-con-arroz.jpg'); 
    background-size: cover; 
    background-position: center;
}

/* ================== ESTILOS GENERALES ================== */
.app-contenedor {
  min-height: 100vh;
  background-color: #2c3e50; 
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 0;
  font-family: 'Montserrat', sans-serif;
}

.selector-disonos {
  display: none !important; /* Eliminamos cualquier rastro del typo anterior */
}

.selector-disenos {
  margin-top: 20px;
  margin-bottom: 20px;
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
  justify-content: center;
}

/* BOTONES INACTIVOS PROTEGIDOS CONTRA NAVEGADORES MÓVILES */
.selector-disenos button {
  appearance: none !important;
  -webkit-appearance: none !important;
  background-color: #f8f9fa !important; /* Un gris blanquecino para romper el 'Force Dark Mode' del celular */
  color: #111111 !important; 
  -webkit-text-fill-color: #111111 !important;
  border: 1px solid #b8c2cc !important;
  padding: 10px 20px;
  border-radius: 5px;
  cursor: pointer;
  font-weight: bold !important;
  opacity: 1 !important;
  display: inline-block !important;
}

/* BOTÓN ACTIVO */
.selector-disenos button.activo {
  background-color: #ff5722 !important;
  background: #ff5722 !important;
  color: #ffffff !important;
  -webkit-text-fill-color: #ffffff !important;
  border-color: #ff5722 !important;
}

.carta-wrapper {
  width: 100%;
  max-width: 100%;
  min-height: 100vh;
  overflow: hidden;
}

/* ================== DISEÑO 1 ================== */
.tema-1 {
  display: flex;
  background-color: #faeedb;
  color: #5c3c21;
}
.t1-col-texto { flex: 1; padding: 40px; }
.t1-col-imagenes {
  width: 280px;
  background-color: #4a2c11; 
  border-radius: 150px 0 0 150px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 20px;
  padding: 40px 20px;
  position: relative;
}
.t1-titulo {
  font-size: 4.5rem;
  font-weight: 900;
  color: #7b421a;
  margin: 0;
  line-height: 1;
}
.t1-subtitulo { font-size: 1.1rem; margin-bottom: 30px; }
.t1-categoria {
  background-color: #bc5516;
  color: white;
  display: inline-block;
  padding: 5px 15px;
  border-radius: 20px;
  font-weight: bold;
  margin-top: 20px;
  margin-bottom: 10px;
}
.t1-lista { list-style: none; padding: 0; margin: 0; }
.t1-lista li {
  display: flex;
  justify-content: space-between;
  margin-bottom: 8px;
  font-weight: 600;
  color: #5c3c21 !important;
}
.t1-precio-badge {
  position: absolute;
  top: -20px;
  right: 20px;
  background: #d86923;
  color: white;
  width: 110px;
  height: 110px;
  border-radius: 50%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  box-shadow: 0 5px 15px rgba(0,0,0,0.3);
}
.t1-precio-badge span { font-size: 2rem; font-weight: bold; line-height: 1; }
.t1-circulo {
  width: 180px;
  height: 180px;
  border-radius: 50%;
  border: 5px solid #d86923;
  margin-left: -100px; 
}

/* ================== DISEÑO 2 (CORREGIDO SOLAPAMIENTO) ================== */
.tema-2 {
  background-color: #1a1a1a;
  color: #e0e0e0;
  display: flex;
  flex-direction: column;
}
.t2-textos { padding: 50px; text-align: center; }

.t2-titulo {
  font-family: 'Cinzel', serif;
  font-size: 4rem;
  letter-spacing: 5px;
  margin: 0 0 15px 0 !important; 
  line-height: 1.4 !important; /* Altura de línea ampliada para que no choque */
  display: block !important;
  font-weight: normal;
  color: #ffffff !important;
}
.t2-subtitulo {
  font-size: 1.2rem;
  letter-spacing: 2px;
  margin-top: 5px !important;
  margin-bottom: 50px !important;
  display: block !important;
  color: #aaaaaa !important;
}
.t2-columnas {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 50px;
  text-align: left;
}
.t2-cat-titulo {
  font-family: 'Cinzel', serif;
  font-size: 1.5rem;
  letter-spacing: 3px;
  border-bottom: 1px solid #444;
  padding-bottom: 10px;
  margin-bottom: 20px;
  color: #ffffff !important;
}
.t2-lista { list-style: none; padding: 0; margin: 0; }
.t2-lista li {
  display: flex;
  align-items: center;
  margin-bottom: 15px;
  color: #ffffff !important;
}
.t2-nombre { 
  font-size: 1rem; 
  color: #ffffff !important; 
}
.t2-puntos {
  flex-grow: 1;
  border-bottom: 1px dotted #888;
  margin: 0 10px;
  position: relative;
  top: 5px;
}
.t2-precio { 
  font-weight: bold; 
  color: #ffffff !important; 
}
.t2-img-inferior {
  width: 100%;
  height: 400px;
}

/* ================== DISEÑO 3 ================== */
.tema-3 {
  background-color: #111111; 
  color: white;
  padding: 40px;
  background-image: radial-gradient(circle at center, #2a2a2a 0%, #111111 70%);
}
.t3-header { text-align: center; margin-bottom: 40px; position: relative; }
.t3-logo {
  position: absolute;
  top: 0; right: 0;
  color: #ffb300;
  text-align: center;
  font-size: 0.8rem;
}
.t3-titulo {
  font-family: 'Permanent Marker', cursive;
  font-size: 2.5rem;
  line-height: 1.2;
  margin: 0;
  color: #ffffff !important;
}
.t3-titulo span {
  font-size: 4rem;
  color: #111 !important;
  background-color: #ffb300;
  padding: 0 15px;
  display: inline-block;
  transform: skew(-10deg);
}
.t3-cuerpo {
  display: flex;
  justify-content: space-between;
}
.t3-col-texto { flex: 1; padding-right: 20px; }
.t3-categoria {
  color: #ffb300 !important;
  font-size: 1.8rem;
  margin-top: 20px;
  margin-bottom: 15px;
  font-family: 'Permanent Marker', cursive;
}
.t3-lista { list-style: none; padding: 0; margin: 0; }
.t3-lista li {
  display: flex;
  justify-content: space-between;
  margin-bottom: 12px;
  font-size: 1.1rem;
  color: #ffffff !important;
}
.t3-nombre { font-weight: bold; color: #ffffff !important;}
.t3-precio { font-weight: bold; color: #ffb300 !important; }
.t3-col-imagenes {
  width: 200px;
  display: flex;
  flex-direction: column;
  gap: 20px;
}
.t3-circulo {
  width: 160px;
  height: 160px;
  border-radius: 50%;
  box-shadow: 0 0 20px rgba(255, 255, 255, 0.1);
}
.t3-footer {
  display: flex;
  justify-content: space-around;
  margin-top: 40px;
  border-top: 2px solid #333;
  padding-top: 20px;
}
.t3-footer-box {
  background: #ffb300;
  color: #111 !important;
  padding: 10px 20px;
  border-radius: 10px;
  text-align: center;
  display: flex;
  flex-direction: column;
}

/* ================== RESPONSIVE SEGURO (CORREGIDO) ================== */
@media (max-width: 768px) {
  
  .selector-disenos {
    margin: 15px 10px !important;
    gap: 8px !important;
  }
  
  /* Aseguramos que el botón inactivo en celular mantenga fondo claro y letras oscuras */
  .selector-disenos button {
    padding: 8px 12px !important;
    font-size: 0.85rem !important;
    color: #111111 !important;
    background-color: #f8f9fa !important;
    -webkit-text-fill-color: #111111 !important;
    border: 1px solid #b8c2cc !important;
  }
  
  /* Botón activo en celular */
  .selector-disenos button.activo {
    background-color: #ff5722 !important;
    background: #ff5722 !important;
    color: #ffffff !important;
    -webkit-text-fill-color: #ffffff !important;
    border-color: #ff5722 !important;
  }

  /* --- DISEÑO 1 --- */
  .tema-1 { flex-direction: column !important; }
  .tema-1 .t1-col-texto { padding: 25px 20px !important; }
  .tema-1 .t1-lista li, 
  .tema-1 .t1-lista li span, 
  .tema-1 .t1-lista li strong {
    color: #5c3c21 !important;
  }
  .t1-col-imagenes { 
    width: 100% !important; 
    border-radius: 0 !important; 
    flex-direction: row !important; 
    flex-wrap: wrap !important; 
    margin-top: 40px !important;
    justify-content: center !important;
  }
  .t1-circulo { margin-left: 0 !important; width: 90px !important; height: 90px !important; }
  .t1-precio-badge { 
    top: -45px !important; 
    right: 50% !important; 
    transform: translateX(50%) !important; 
    width: 80px !important; 
    height: 80px !important;
  }
  .t1-precio-badge span { font-size: 1.5rem !important; color: #ffffff !important;}
  
  /* --- DISEÑO 2 --- */
  .t2-textos { padding: 25px !important; }
  .t2-titulo { font-size: 2.8rem !important; margin-bottom: 10px !important; line-height: 1.3 !important; }
  .t2-subtitulo { margin-bottom: 35px !important; }
  .t2-columnas { grid-template-columns: 1fr !important; gap: 30px !important; }
  .t2-lista li, .t2-nombre, .t2-precio { color: #ffffff !important; }
  .t2-img-inferior { height: 250px !important; }
  
  /* --- DISEÑO 3 --- */
  .tema-3 { padding: 20px !important; }
  .t3-cuerpo { flex-direction: column !important; }
  .t3-col-texto { padding-right: 0 !important; }
  .t3-lista li, .t3-nombre { color: #ffffff !important; }
  .t3-col-imagenes { 
    width: 100% !important; 
    flex-direction: row !important; 
    justify-content: center !important; 
    margin-top: 30px !important;
    gap: 10px !important;
  }
  .t3-circulo { width: 90px !important; height: 90px !important; }
  .t3-footer { flex-direction: column !important; gap: 15px !important; }
  .t3-footer-box strong { color: #111111 !important; }
}
</style>
