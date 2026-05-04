<template>
    <CardBase :title="$t('V2C3L0')" :content="$t('V2C3L1')" :card-number="3" :background-front-image="'C3.png'" :background-back-image="'C3-back.png'">
        <template v-slot:back-content>
            <div id="card3-back-label1" class="label black set-one">
                <p id="card3-back-text1" class="font-medium">{{ $t('V2C0L0') + ' ' + "1"}}</p>
            </div>
            <div class="horizontal-center vertical-center label back-set-container-one">

                <p class="label font-medium card-number black">3</p>
            </div>
            <div class="label logo-icon-container-one">
                <div class="logo-icon"></div>
            </div>
        </template>
    </CardBase>
</template>

<script>
import CardBase from "@/components/base/CardBase.vue";

export default {
    name: "CardOne",
    components: {
        CardBase,
    },
    data() {
        return {
            imageType: process.env.VUE_APP_IMAGE_TYPE || 'png',
        };
    },
};
</script>
<style>
.position-back-card3 {
    /* border: solid red 0.5px; */
    top: calc(101px * var(--scale-factor-height));
    left: calc(163px * var(--scale-factor-width));
    width: calc(266px * var(--scale-factor-width));
    height: calc(211px * var(--scale-factor-height));
    text-align: center;
}
</style>
