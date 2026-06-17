<template>
    <section data-background-size="cover">
        <div class="container">
            <div class="label frame-container">
                <div class="frame"></div>
            </div>
            <div id="card0-label0" class="label main-title card0-label0-position">
                <h1 id="card0-text0">{{ $t('V2C0L4') }}</h1>
            </div>
            <div id="card0-label1" class="label card0-label1-position">
                <p id="card0-text1">{{$t('V2C0L5')}}</p>
            </div>
        </div>
    </section>
</template>

<script>

</script>

<!-- pour une résolution de 470x693 -->
<style>

.main-title {
    /* border: solid red 0.5px; */
    top: calc(54px * var(--scale-factor-height));
    left: calc(54px * var(--scale-factor-width));
    width: calc(513px * var(--scale-factor-width));
    height: calc(44px * var(--scale-factor-height));
    text-align: left;

}

.card0-label1-position {
    top: calc(100px * var(--scale-factor-height));
    left: calc(54px * var(--scale-factor-width));
    width: calc(478px * var(--scale-factor-width));
    height: calc(236px * var(--scale-factor-height));
    text-align: justify;
    font-weight: 400;
    color : #24255D;
    /* border: red solid 0.5px; */
}


</style>