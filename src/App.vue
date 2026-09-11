<script setup>
import { ref } from "vue"
import { useLocalStorage } from "@vueuse/core"

const barberos = ["Don Ramiro", "Carlos", "Andres"]
const tiposServicio = ["Corte Clasico", "Corte moderno", "Barba", "Corte + barba", "Cejas", "Tinte"]
// Estos tres son excluyentes entre sí: solo se puede elegir uno de los tres
const grupoExcluyente = ["Corte Clasico", "Corte moderno", "Corte + barba"]
const preciosServicios = {
  "corte clasico": 15000,
  "corte moderno": 18000,
  "barba": 10000,
  "corte + barba": 25000,
  "cejas": 5000,
  "tinte": 30000
  
}

// Fecha de hoy (para comparar) y fecha mínima seleccionable (día siguiente)
const hoy = new Date().toISOString().split("T")[0]
const manana = new Date(Date.now() + 24 * 60 * 60 * 1000).toISOString().split("T")[0]

// Límites de horario permitido
const horaMinima = "08:00"
const horaMaxima = "20:00"

const servicios = useLocalStorage("barberia-servicios", [])

// vista actual: "pendientes" o "completados"
const vista = ref("pendientes")

const mostrarModal = ref(false)
// id del servicio que se está editando (null = modo "nuevo servicio")
const editandoId = ref(null)

const nuevoServicio = ref({
  cliente: "",
  serviciosSeleccionados: [],
  barbero: "",
  fecha: "",
  hora: "",
  precio: 0,
  metodoPago: "",
  estadoPago: "Pendiente"
})


function formatearCOP(valor) {
  return new Intl.NumberFormat("es-CO", {
    style: "currency",
    currency: "COP",
    minimumFractionDigits: 0
  }).format(valor || 0)
}


const alertaVisible = ref(false)
const alertaMensaje = ref("")

function mostrarAlerta(mensaje) {
  alertaMensaje.value = mensaje
  alertaVisible.value = true
}

function cerrarAlerta() {
  alertaVisible.value = false
  alertaMensaje.value = ""
}


const confirmVisible = ref(false)
const confirmMensaje = ref("")
const confirmCallback = ref(null)

function mostrarConfirmacion(mensaje, callback) {
  confirmMensaje.value = mensaje
  confirmCallback.value = callback
  confirmVisible.value = true
}

function aceptarConfirmacion() {
  if (typeof confirmCallback.value === "function") {
    confirmCallback.value()
  }
  cerrarConfirmacion()
}

function cerrarConfirmacion() {
  confirmVisible.value = false
  confirmMensaje.value = ""
  confirmCallback.value = null
}

function actualizarPrecio() {
  let total = 0
  for (const s of nuevoServicio.value.serviciosSeleccionados) {
    total += preciosServicios[s.toLowerCase()] || 0
  }
  nuevoServicio.value.precio = total
}

// Se llama al marcar/desmarcar un checkbox de servicio.
// Si el que se acaba de marcar es del grupo excluyente (Corte Clasico / Corte moderno / Corte + barba),
// desmarca cualquier otro del mismo grupo que estuviera seleccionado.
function alCambiarServicio(tipo) {
  const esDelGrupoExcluyente = grupoExcluyente.includes(tipo)
  const quedoSeleccionado = nuevoServicio.value.serviciosSeleccionados.includes(tipo)

  if (esDelGrupoExcluyente && quedoSeleccionado) {
    nuevoServicio.value.serviciosSeleccionados = nuevoServicio.value.serviciosSeleccionados.filter(
      s => s === tipo || !grupoExcluyente.includes(s)
    )
  }

  actualizarPrecio()
}

// Los servicios se guardan unidos con " | " (para poder separarlos bien al editar,
// ya que "Corte + barba" ya trae un " + " en su propio nombre).
// Para mostrarlos en pantalla se reemplaza por " + ", que es más natural de leer.
function formatearServicios(tipoServicio) {
  return tipoServicio.split(" | ").join(" + ")
}

function abrirModal() {
  editandoId.value = null
  mostrarModal.value = true
}

function editarServicio(servicio) {
  editandoId.value = servicio.id
  nuevoServicio.value = {
    cliente: servicio.cliente,
    serviciosSeleccionados: servicio.tipoServicio.split(" | "),
    barbero: servicio.barbero,
    fecha: servicio.fecha,
    hora: servicio.hora,
    precio: servicio.precio,
    metodoPago: servicio.metodoPago,
    estadoPago: servicio.estadoPago
  }
  mostrarModal.value = true
}

function cerrarModal() {
  mostrarModal.value = false
  editandoId.value = null
  nuevoServicio.value = {
    cliente: "",
    serviciosSeleccionados: [],
    barbero: "",
    fecha: "",
    hora: "",
    precio: 0,
    metodoPago: "",
    estadoPago: "Pendiente"
  }
}

// Guarda el valor que el usuario va eligiendo en el select de cada card,
// mientras no presione "Actualizar estado" no se aplica al servicio real.
const estadoPagoTemporal = ref({})

function obtenerEstadoTemporal(servicio) {
  return estadoPagoTemporal.value[servicio.id] ?? servicio.estadoPago
}

function actualizarEstadoPago(servicio) {
  const nuevoEstado = estadoPagoTemporal.value[servicio.id]
  if (nuevoEstado) {
    servicio.estadoPago = nuevoEstado
  }
  delete estadoPagoTemporal.value[servicio.id]
}

function eliminarServicio(id) {

  mostrarConfirmacion(
    "¿Seguro que quieres eliminar este servicio? Esta acción no se puede deshacer.",
    () => {
      servicios.value = servicios.value.filter(s => s.id !== id)
    }
  )
}

function guardarServicio() {
  const cliente = nuevoServicio.value.cliente.trim()
  const barbero = nuevoServicio.value.barbero.trim()
  const fecha = nuevoServicio.value.fecha
  const hora = nuevoServicio.value.hora
  const metodoPago = nuevoServicio.value.metodoPago

  
  if (!cliente) {
    mostrarAlerta("Te falta el nombre del cliente.")
    return
  }

  if (nuevoServicio.value.serviciosSeleccionados.length === 0) {
    mostrarAlerta("Selecciona al menos un servicio.")
    return
  }

  if (!barbero) {
    mostrarAlerta("Selecciona un barbero.")
    return
  }

  if (!fecha) {
    mostrarAlerta("Te falta la fecha del servicio.")
    return
  }

  if (fecha <= hoy) {
    mostrarAlerta("Esa fecha no está disponible. Elige una fecha a partir de mañana.")
    return
  }

  if (!hora) {
    mostrarAlerta("Te falta la hora del servicio.")
    return
  }

  if (hora < horaMinima || hora > horaMaxima) {
    mostrarAlerta(`El horario debe estar entre las ${horaMinima} y las ${horaMaxima}. Elige una hora dentro de ese rango.`)
    return
  }

  if (!metodoPago) {
    mostrarAlerta("Selecciona el método de pago.")
    return
  }

  if (editandoId.value) {
    // Modo edición: buscamos el servicio y actualizamos sus datos
    const servicio = servicios.value.find(s => s.id === editandoId.value)
    if (servicio) {
      servicio.cliente = cliente
      servicio.tipoServicio = nuevoServicio.value.serviciosSeleccionados.join(" | ")
      servicio.barbero = barbero
      servicio.fecha = fecha
      servicio.hora = hora
      servicio.precio = nuevoServicio.value.precio
      servicio.metodoPago = metodoPago
      servicio.estadoPago = nuevoServicio.value.estadoPago
    }
  } else {
    // Modo creación: agregamos un servicio nuevo
    servicios.value.push({
      id: Date.now(),
      cliente: cliente,
      tipoServicio: nuevoServicio.value.serviciosSeleccionados.join(" | "),
      barbero: barbero,
      fecha: fecha,
      hora: hora,
      precio: nuevoServicio.value.precio,
      metodoPago: metodoPago,
      estadoPago: nuevoServicio.value.estadoPago,
      calificacion: 0,
      observaciones: "",
      finalizado: false
    })
  }

  cerrarModal()
}

const mostrarModalFinalizar = ref(false)
const servicioSeleccionadoId = ref(null)
const finalizacion = ref({
  calificacion: 5,
  observaciones: ""
})

function abrirModalFinalizar(servicio) {
  servicioSeleccionadoId.value = servicio.id
  finalizacion.value = {
    calificacion: servicio.calificacion || 5,
    observaciones: servicio.observaciones || ""
  }
  mostrarModalFinalizar.value = true
}

function cerrarModalFinalizar() {
  mostrarModalFinalizar.value = false
  servicioSeleccionadoId.value = null
}

function guardarFinalizacion() {
  const servicio = servicios.value.find(s => s.id === servicioSeleccionadoId.value)
  if (servicio) {
    servicio.calificacion = finalizacion.value.calificacion
    servicio.observaciones = finalizacion.value.observaciones
    servicio.finalizado = true
  }
  cerrarModalFinalizar()
}
</script>

<template>
  <div class="contenedor">
    <h1>💈Barbería Don Ramiro💈</h1>

    <div class="tabs">
      <button :class="{ 'tab-activo': vista === 'pendientes' }" @click="vista = 'pendientes'">
        Pendientes
      </button>
      <button :class="{ 'tab-activo': vista === 'completados' }" @click="vista = 'completados'">
        Completados
      </button>
    </div>

    <!-- Sección Pendientes -->
    <div class="tarjetas" v-if="vista === 'pendientes'">
      <div class="card" v-for="servicio in servicios.filter(s => !s.finalizado)" :key="servicio.id">
        <div class="card-header">
          <h3>{{ servicio.cliente }}</h3>
          <span
            class="badge"
            :class="{
              'badge-pagado': servicio.estadoPago === 'Pagado',
              'badge-pendiente': servicio.estadoPago === 'Pendiente',
              'badge-fiado': servicio.estadoPago === 'Fiado'
            }"
          >
            {{ servicio.estadoPago }}
          </span>
        </div>

        <div class="card-body">
          <div class="fila">
            <span class="etiqueta">Servicio</span>
            <span class="valor">{{ formatearServicios(servicio.tipoServicio) }}</span>
          </div>
          <div class="fila">
            <span class="etiqueta">Barbero</span>
            <span class="valor">{{ servicio.barbero }}</span>
          </div>
          <div class="fila">
            <span class="etiqueta">Fecha</span>
            <span class="valor">{{ servicio.fecha }}</span>
          </div>
          <div class="fila">
            <span class="etiqueta">Hora</span>
            <span class="valor">{{ servicio.hora }}</span>
          </div>
          <div class="fila">
            <span class="etiqueta">Precio</span>
            <!-- ANTES: ${{ servicio.precio }} -->
            <span class="valor precio">{{ formatearCOP(servicio.precio) }}</span>
          </div>
          <div class="fila">
            <span class="etiqueta">Pago</span>
            <span class="valor">{{ servicio.metodoPago }}</span>
          </div>
        </div>

        <div class="card-footer">
          <div v-if="servicio.estadoPago !== 'Pagado'" class="campo campo-estado">
            <label>Cambiar estado de pago</label>
            <div class="fila-estado">
              <select
                :value="obtenerEstadoTemporal(servicio)"
                @change="e => (estadoPagoTemporal[servicio.id] = e.target.value)"
              >
                <option value="Pendiente">Pendiente</option>
                <option value="Fiado">Fiado</option>
                <option value="Pagado">Pagado</option>
              </select>
              <button class="btn-actualizar-estado" @click="actualizarEstadoPago(servicio)">
                Actualizar
              </button>
            </div>
          </div>

          <div class="acciones-fila">
            <button class="btn-editar" @click="editarServicio(servicio)">Editar</button>
            <button class="btn-eliminar" @click="eliminarServicio(servicio.id)">Eliminar</button>
          </div>

          <button
            class="btn-finalizar"
            :disabled="servicio.estadoPago !== 'Pagado'"
            @click="abrirModalFinalizar(servicio)"
          >
            Finalizar servicio
          </button>
          <p v-if="servicio.estadoPago !== 'Pagado'" class="aviso-finalizar">
            Debes marcar como Pagado para poder finalizar
          </p>
        </div>
      </div>
    </div>

    <!-- Sección Completados -->
    <div class="tarjetas" v-else>
      <div class="card" v-for="servicio in servicios.filter(s => s.finalizado)" :key="servicio.id">
        <div class="card-header">
          <h3>{{ servicio.cliente }}</h3>
          <span
            class="badge"
            :class="{
              'badge-pagado': servicio.estadoPago === 'Pagado',
              'badge-pendiente': servicio.estadoPago === 'Pendiente',
              'badge-fiado': servicio.estadoPago === 'Fiado'
            }"
          >
            {{ servicio.estadoPago }}
          </span>
        </div>

        <div class="card-body">
          <div class="fila">
            <span class="etiqueta">Servicio</span>
            <span class="valor">{{ formatearServicios(servicio.tipoServicio) }}</span>
          </div>
          <div class="fila">
            <span class="etiqueta">Barbero</span>
            <span class="valor">{{ servicio.barbero }}</span>
          </div>
          <div class="fila">
            <span class="etiqueta">Fecha</span>
            <span class="valor">{{ servicio.fecha }}</span>
          </div>
          <div class="fila">
            <span class="etiqueta">Hora</span>
            <span class="valor">{{ servicio.hora }}</span>
          </div>
          <div class="fila">
            <span class="etiqueta">Precio</span>
            <!-- ANTES: ${{ servicio.precio }} -->
            <span class="valor precio">{{ formatearCOP(servicio.precio) }}</span>
          </div>
          <div class="fila">
            <span class="etiqueta">Pago</span>
            <span class="valor">{{ servicio.metodoPago }}</span>
          </div>
        </div>

        <div class="card-footer">
          <div class="resultado">
            <p class="estrellas">⭐ {{ servicio.calificacion }} / 5</p>
            <p v-if="servicio.observaciones" class="observaciones">
              "{{ servicio.observaciones }}"
            </p>
          </div>
        </div>
      </div>
    </div>

    <button class="btn-agregar" title="Agregar servicio" @click="abrirModal">+</button>
  </div>

  <!-- Modal: Nuevo servicio / Editar servicio -->
  <div class="modal-fondo" v-if="mostrarModal">
    <div class="modal">
      <h2>{{ editandoId ? "Editar servicio" : "Nuevo servicio" }}</h2>

      <div class="grid-form">
        <div class="campo campo-completo">
          <label>Cliente</label>
          <input v-model="nuevoServicio.cliente" type="text" placeholder="Nombre del cliente" />
        </div>

        <div class="campo campo-completo">
          <label>Servicios (Corte Clasico, Corte moderno y Corte + barba son excluyentes entre sí; el resto se puede combinar)</label>
          <div class="checkbox-grupo">
            <label v-for="tipo in tiposServicio" :key="tipo" class="checkbox-item">
              <input
                type="checkbox"
                :value="tipo"
                v-model="nuevoServicio.serviciosSeleccionados"
                @change="alCambiarServicio(tipo)"
              />
              {{ tipo }}
            </label>
          </div>
        </div>

        <div class="campo">
          <label>Barbero</label>
          <select v-model="nuevoServicio.barbero">
            <option value="">Selecciona...</option>
            <option v-for="barbero in barberos" :key="barbero" :value="barbero">{{ barbero }}</option>
          </select>
        </div>

        <div class="campo">
          <label>Precio total</label>
          <!-- ANTES: ${{ nuevoServicio.precio }} -->
          <p class="precio-mostrado">{{ formatearCOP(nuevoServicio.precio) }}</p>
        </div>

        <div class="campo">
          <label>Fecha (desde mañana)</label>
          <input v-model="nuevoServicio.fecha" type="date" :min="manana" />
        </div>

        <div class="campo">
          <label>Hora (8:00am - 8:00pm)</label>
          <input v-model="nuevoServicio.hora" type="time" :min="horaMinima" :max="horaMaxima" />
        </div>

        <div class="campo">
          <label>Método de pago</label>
          <select v-model="nuevoServicio.metodoPago">
            <option value="">Selecciona...</option>
            <option value="Efectivo">Efectivo</option>
            <option value="Transferencia">Transferencia</option>
            <option value="Tarjeta">Tarjeta</option>
          </select>
        </div>

        <div class="campo">
          <label>Estado del pago</label>
          <select v-model="nuevoServicio.estadoPago">
            <option value="Pagado">Pagado</option>
            <option value="Pendiente">Pendiente</option>
            <option value="Fiado">Fiado</option>
          </select>
        </div>
      </div>

      <div class="modal-botones">
        <button class="btn-secundario" @click="cerrarModal">Cancelar</button>
        <button class="btn-primario" @click="guardarServicio">
          {{ editandoId ? "Actualizar" : "Guardar" }}
        </button>
      </div>
    </div>
  </div>

  <!-- Modal: Finalizar servicio -->
  <div class="modal-fondo" v-if="mostrarModalFinalizar">
    <div class="modal modal-chico">
      <h2>Finalizar servicio</h2>

      <div class="campo">
        <label>Calificación</label>
        <select v-model="finalizacion.calificacion">
          <option :value="1">⭐ 1</option>
          <option :value="2">⭐⭐ 2</option>
          <option :value="3">⭐⭐⭐ 3</option>
          <option :value="4">⭐⭐⭐⭐ 4</option>
          <option :value="5">⭐⭐⭐⭐⭐ 5</option>
        </select>
      </div>

      <div class="campo">
        <label>Observaciones</label>
        <textarea v-model="finalizacion.observaciones" placeholder="Opcional"></textarea>
      </div>

      <div class="modal-botones">
        <button class="btn-secundario" @click="cerrarModalFinalizar">Cancelar</button>
        <button class="btn-primario" @click="guardarFinalizacion">Guardar</button>
      </div>
    </div>
  </div>


  <div class="modal-fondo alerta-fondo" v-if="alertaVisible">
    <div class="modal modal-chico modal-alerta">
      <h2>⚠️ Aviso</h2>
      <p class="alerta-texto">{{ alertaMensaje }}</p>
      <div class="modal-botones">
        <button class="btn-primario" @click="cerrarAlerta">Entendido</button>
      </div>
    </div>
  </div>

  <div class="modal-fondo alerta-fondo" v-if="confirmVisible">
    <div class="modal modal-chico modal-alerta">
      <h2>🗑️ Confirmar</h2>
      <p class="alerta-texto">{{ confirmMensaje }}</p>
      <div class="modal-botones">
        <button class="btn-secundario" @click="cerrarConfirmacion">Cancelar</button>
        <button class="btn-eliminar btn-confirmar-eliminar" @click="aceptarConfirmacion">Sí, eliminar</button>
      </div>
    </div>
  </div>
</template>