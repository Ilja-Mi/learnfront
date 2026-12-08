<script setup>
const props = defineProps({
    date: { type: String, required: true },
    minimum: Number,
    maximum: Number,
    rain: Number,
});

const dateFormat = new Intl.DateTimeFormat('et-EE', { weekday: 'long', day: 'numeric', month: 'long', timeZone: 'UTC' });
const numberFormat = new Intl.NumberFormat('et-EE');
function measure(value, unit) {
    return value == null ? 'Andmed puuduvad' : numberFormat.format(value) + ' ' + unit;
}
</script>

<template>
    <article class="box">
        <h2 class="title is-5"><time :datetime="date">{{ dateFormat.format(new Date(props.date)) }}</time></h2>
        <dl>
            <dt>Madalaim temperatuur</dt><dd>{{ measure(minimum, '°C') }}</dd>
            <dt>Kõrgeim temperatuur</dt><dd>{{ measure(maximum, '°C') }}</dd>
            <dt>Sademed</dt><dd>{{ measure(rain, 'mm') }}</dd>
        </dl>
    </article>
</template>
