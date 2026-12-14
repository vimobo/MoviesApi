<script setup>
const fallback = import.meta.env.BASE_URL + 'image.png'

defineProps(["Image",
    "Title",
    "Year",
    "Rated",
    "Released",
    "Runtime",
    "Genre",
    "Director",
    "Writer",
    "Actors",
     "Plot"])
defineEmits(["close"])

</script>



<template>

    <div class="overlay" @click.self="$emit('close')">
        <div class="detail">
            <button class="close" @click.stop="$emit('close')" aria-label="Close">✕</button>

            <img class="poster" :src="Image" @error="$event.target.src = fallback" alt="">

            <div class="info">
                <h2>{{ Title }}</h2>
                <p class="meta">
                    <span>{{ Year }}</span>
                    <span class="rated">{{ Rated }}</span>
                    <span>{{ Runtime }}</span>
                </p>
                <p class="plot">{{ Plot }}</p>
                <p><strong>Genre:</strong> {{ Genre }}</p>
                <p><strong>Released:</strong> {{ Released }}</p>
                <p><strong>Director:</strong> {{ Director }}</p>
                <p><strong>Writer:</strong> {{ Writer }}</p>
                <p><strong>Actors:</strong> {{ Actors }}</p>
            </div>
        </div>
    </div>
</template>

<style scoped>
/* fondo oscuro que tapa toda la pantalla */
.overlay {
    position: fixed;
    inset: 0;
    z-index: 100;
    display: flex;
    align-items: center;
    justify-content: center;
    background: rgba(0, 0, 0, 0.8);
}

/* la ficha ocupa el 90% de la pantalla */
.detail {
    position: relative;
    display: flex;
    gap: 40px;
    width: 90vw;
    height: 90vh;
    padding: 40px;
    overflow-y: auto;
    background: #181818;
    border-radius: 10px;
    box-shadow: 0 10px 50px #000;
}

.poster {
    height: 100%;
    max-width: 40%;
    object-fit: contain;
    align-self: flex-start;
}

.info {
    flex: 1;
    line-height: 1.6;
    color: #bcbcbc;
}

.info h2 {
    margin: 0 0 10px;
    font-size: 3rem;
    line-height: 1.1;
    color: #fff;
}

.info strong {
    color: #777;
}

.meta {
    display: flex;
    gap: 15px;
}

.rated {
    padding: 0 8px;
    border: 1px solid #777;
}

.plot {
    font-size: 1.2rem;
    color: #fff;
}

.close {
    position: absolute;
    top: 15px;
    right: 15px;
    width: 40px;
    height: 40px;
    padding: 0;
    border-radius: 50%;
}

/* móvil: póster arriba y texto debajo */
@media (max-width: 700px) {
    .detail {
        flex-direction: column;
        gap: 20px;
        padding: 20px;
    }

    .poster {
        height: auto;
        max-width: 100%;
        align-self: center;
    }
}
</style>
