<template>
    <section data-background-size="cover">
        <div class="container">
            <div id="card23-label0" class="label horizontal-center card23-label0-position">
                <h1 id="card23-text0">{{ $t('V2C999L1') }}</h1>
            </div>
            <div id="card23-label1" class="label card23-label1-position">
                <p id="card23-text1">{{ $t('V2C999L2') }}</p>
            </div>
            <div id="card23-label2" class="label horizontal-center card23-label2-position">
                <h1 id="card23-text2">{{ $t('V2C999L3') }}</h1>
            </div>
            <div id="card23-label3" class="label horizontal-center card23-label3-position">
                <p id="card23-text3">{{ $t('V2C999L4') }}</p>
            </div>
            <div id="card23-label4" class="label horizontal-center card23-label4-position">
                <p id="card23-text4">{{ $t('V2C999L5') }}</p>
            </div>
            <div id="card23-label5" class="label horizontal-center card23-label5-position">
                <h1 id="card23-text5">{{ $t('V2C999L6') }}</h1>
            </div>
            <div id="card23-label6" class="label horizontal-center card23-label6-position">
                <p id="card23-text6">{{ $t('V2C999L7') }}</p>
            </div>
            <div id="card23-label7" class="label horizontal-center card23-label7-position">
                <h1 id="card23-text7">{{ $t('V2C999L8') }}</h1>
            </div>
            <div class="label black front-card-label2-position">
               <p>{{ "Climate Fresk - " + $t('V2C0L1') + " - " + $t('V2C0L2') + " - " + $t('V2C0L4') + " - 04/08/2026"}}</p>
            </div>
            <div class="label qr-code-key-container">
                <div class="qr-code-key"></div>
            </div>
            <div class="label cc-container">
                <div class="cc"></div>
            </div>
            <div class="label logo-container-back">
                <div class="logo-black"></div>
                <p class="url">climatefresk.org</p>
            </div>
            <div class="label frame-container">
                <div class="frame"></div>
            </div>
        </div>
    </section>
</template>

<script>
</script>

<!-- pour une résolution de 470x693 -->
<style>

.qr-code-key {
    width: 100%;
    height: 100%;
    background-image: url('@/assets/qr-code/qr-siteweb-en.png');
    background-size: contain;
}

.qr-code-key-container {
    top: calc(260px * var(--scale-factor));
    left: calc(436px * var(--scale-factor));
    width: calc(88px * var(--scale-factor));
    height: calc(85px * var(--scale-factor));
}

.logo-container-back {
    top: calc(287px * var(--scale-factor-height));
    left: calc(93px * var(--scale-factor-width));
    width: calc(146px * var(--scale-factor-width));
    height: calc(55px * var(--scale-factor-height));
}

.cc {
    width: 100%;
    height: 100%;
    background-image: url('@/assets/creative-commons.png');
    background-size: contain;
}

.cc-container {
    top: calc(104px * var(--scale-factor-height));
    left: calc(450px * var(--scale-factor-width));
    width: calc(74px * var(--scale-factor-width));
    height: calc(27px * var(--scale-factor-height));
}

.card23-label0-position {
    top: calc(63px * var(--scale-factor-height));
    left: calc(56px * var(--scale-factor-width));
    width: calc(464px * var(--scale-factor-width));
    height: calc(35px * var(--scale-factor-height));
    text-align: left;
    /* border: red solid; */
}

.card23-label1-position h1 {
    font-size : 16px;
    /* border: red solid; */
}

.card23-label1-position {
    top: calc(101px * var(--scale-factor-height));
    left: calc(56px * var(--scale-factor-width));
    width: calc(387px * var(--scale-factor-width));
    height: calc(53px * var(--scale-factor-height));
    text-align: left; 
    color : #24255D;
    font-weight: 400;
    font-size : 16px;
    /* border: red solid; */
}

.card23-label1-position p {
    font-size : 16px;
    /* border: red solid; */
}

.card23-label2-position {
    top: calc(174px * var(--scale-factor-height));
    left: calc(56px * var(--scale-factor-width));
    width: calc(235px * var(--scale-factor-width));
    height: calc(27px * var(--scale-factor-height));
    text-align: left;
    /* border: red solid; */
}

.card23-label2-position h1 {
    font-size : 16px;
    /* border: red solid; */
}

.card23-label3-position {
    top: calc(219px * var(--scale-factor-height));
    left: calc(56px * var(--scale-factor-width));
    width: calc(217px * var(--scale-factor-width));
    height: calc(27px * var(--scale-factor-height));
    color : #24255D;
    font-weight: 400;
    text-align: left;
    /* border: red solid; */
}

.card23-label3-position p {
    font-size : 16px;
    /* border: red solid; */
}

.card23-label4-position {
    top: calc(199px * var(--scale-factor-height));
    left: calc(56px * var(--scale-factor-width));
    width: calc(235px * var(--scale-factor-width));
    height: calc(20px * var(--scale-factor-height));
    text-align: left;
    color : #24255D;
    font-weight: 400;
    /* border: red solid; */
}

.card23-label4-position p {
    font-size : 16px;
    /* border: red solid; */
}

.card23-label5-position {
    top: calc(174px * var(--scale-factor-height));
    left: calc(300px * var(--scale-factor-width));
    width: calc(235px * var(--scale-factor-width));
    height: calc(27px * var(--scale-factor-height));
    text-align: left;
    /* border: red solid; */
}

.card23-label5-position h1 {
    font-size : 16px;
    /* border: red solid; */
}

.card23-label6-position {
    top: calc(199px * var(--scale-factor-height));
    left: calc(300px * var(--scale-factor-width));
    width: calc(235px * var(--scale-factor-width));
    height: calc(20px * var(--scale-factor-height));
    font-weight: 400;
    color : #24255D;
    text-align: left;
    /* border: red solid; */
}

.card23-label6-position p {
    font-size : 16px;
    /* border: red solid; */
}

.card23-label7-position {
    top: calc(263px * var(--scale-factor-height));
    left: calc(298px * var(--scale-factor-width));
    width: calc(124px * var(--scale-factor-width));
    height: calc(71px * var(--scale-factor-height));
    line-height: 12px;
    text-align: center;
    /* border: red solid; */
}

.card23-label7-position p {
    font-size : 16px;
    /* border: red solid; */
}



</style>
