<template>
  <q-page class="pagina-equipo q-pa-md">
    <!-- Encabezado del Equipo -->
    <div class="encabezado-del-equipo row justify-center q-mb-lg">
      <div class="col-12 text-center">
        <h1 class="text-h4 text-bold">UES FC</h1>
        <q-img
          src="images/equipo-1-06092025.jpg"
          alt="Foto del equipo"
          style="max-width: 900px; width: 100%; border-radius: 8px"
          spinner-color="primary"
          :ratio="16 / 9"
        />
      </div>
    </div>

    <!-- Sección de Entrenadores y Jugadores -->
    <div class="row justify-center">
      <!-- Contenedor Entrenadores-->
      <!-- Pantallas extra largas col-xl-2 -->
      <!-- Pantallas largas col-lg-3 -->
      <!-- Pantallas medianas col-md-12, col-md-4/Entrenador-->
      <!-- Pantallas pequeñas y extra pequeñas col-''-12, col-''-3/Entrenador-->
      <div class="col-xs-12 col-sm-12 col-md-12 col-lg-3 col-xl-2">
        <h2 class="text-h6 q-mb-sm text-center">Cuerpo Técnico</h2>
        <div class="row q-col-gutter-md justify-center">
          <div
            v-for="entrenador in entrenadores"
            :key="entrenador.nombre"
            class="col-xs-12 col-sm-12 col-md-3 col-lg-12 col-xl-12"
          >
            <q-card class="q-pa-sm q-mx-auto flex flex-center" style="max-width: 240px">
              <q-img
                :src="entrenador.foto"
                :alt="entrenador.nombre"
                style="
                  width: 100%;
                  max-width: 160px;
                  aspect-ratio: 1 / 1;
                  object-fit: cover;
                  object-position: center top;
                  border-radius: 50%;
                "
                class="q-mx-auto q-mb-sm"
              />
              <q-card-section class="text-center">
                <div class="text-subtitle2">{{ entrenador.nombre }}</div>
                <div class="text-caption">{{ entrenador.descripcion }}</div>
              </q-card-section>
            </q-card>
          </div>
        </div>
      </div>

      <!-- Contenedor Jugadores -->
      <!-- Pantallas extra largas col-xl-10, col-xl-2/jugador-->
      <!-- Pantallas largas col-lg-9, col-lg-3 o col-lg-4/jugador-->
      <!-- Pantallas medianas col-lg-9, -->
      <!-- Pantallas pequeñas col-md-3 -->
      <div class="col-xs-12 col-sm-12 col-md-12 col-lg-9 col-xl-10">
        <h2 class="text-h6 q-mb-sm text-center">Jugadores</h2>
        <div class="row q-col-gutter-lg">
          <div
            v-for="(grupo, posicion) in jugadoresPorPosicion"
            :key="posicion"
            class="col-xs-12 col-sm-12 col-md-3 col-lg-3 col-xl-3"
          >
            <h3 class="text-subtitle1 text-center q-mb-sm">{{ posicion }}s</h3>
            <div class="row q-col-gutter-md justify-center">
              <div
                v-for="jugador in grupo"
                :key="jugador.nombre"
                class="col-xs-6 col-sm-6 col-md-12 col-lg-12"
              >
                <q-card class="q-pa-sm q-mx-auto flex flex-center" style="max-width: 240px">
                  <q-img
                    :src="jugador.foto"
                    :alt="jugador.nombre"
                    style="
                      width: 100%;
                      max-width: 200px;
                      aspect-ratio: 1 / 1;
                      object-fit: cover;
                      object-position: center top;
                    "
                    class="q-mx-auto q-mb-sm"
                  />
                  <q-card-section class="text-center">
                    <div class="text-subtitle2">{{ jugador.nombre }}</div>
                    <div class="text-caption">{{ jugador.posicion }}</div>
                  </q-card-section>
                </q-card>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </q-page>
</template>

<script>
export default {
  data() {
    return {
      entrenadores: [
        {
          nombre: 'Pufi Trann',
          descripcion: 'Confianza y durabilidad',
          foto: 'images/jugador-2-06092025.webp',
        },
        {
          nombre: 'Hlati Trann',
          descripcion: 'Confianza y durabilidad',
          foto: 'images/jugador-2-06092025.webp',
        },
        {
          nombre: 'Alan Haftman',
          descripcion: 'Confianza y durabilidad',
          foto: 'images/jugador-2-06092025.webp',
        },
      ],
      jugadores: [
        { nombre: 'Richards', posicion: 'Delantero', foto: 'images/jugador-1-06092025.webp' },
        { nombre: 'Giovani', posicion: 'Volante', foto: 'images/jugador-1-06092025.webp' },
        { nombre: 'Marvin', posicion: 'Defensa', foto: 'images/jugador-1-06092025.webp' },
        { nombre: 'Álvaro', posicion: 'Portero', foto: 'images/jugador-1-06092025.webp' },
        { nombre: 'Pablo', posicion: 'Delantero', foto: 'images/jugador-1-06092025.webp' },
        { nombre: 'Juan', posicion: 'Volante', foto: 'images/jugador-1-06092025.webp' },
        { nombre: 'Luis', posicion: 'Defensa', foto: 'images/jugador-1-06092025.webp' },
        { nombre: 'Andrés', posicion: 'Portero', foto: 'images/jugador-1-06092025.webp' },
        { nombre: 'Pedro', posicion: 'Delantero', foto: 'images/jugador-1-06092025.webp' },
        { nombre: 'Jhonatan', posicion: 'Volante', foto: 'images/jugador-1-06092025.webp' },
        { nombre: 'Alberto', posicion: 'Defensa', foto: 'images/jugador-1-06092025.webp' },
        { nombre: 'Roberto', posicion: 'Portero', foto: 'images/jugador-1-06092025.webp' },
      ],
    }
  },
  computed: {
    jugadoresPorPosicion() {
      const grupos = {
        Delantero: [],
        Volante: [],
        Defensa: [],
        Portero: [],
      }

      this.jugadores.forEach((jugador) => {
        const pos = jugador.posicion
        if (grupos[pos]) {
          grupos[pos].push(jugador)
        }
      })

      return grupos
    },
  },
}
</script>

<style scoped></style>
