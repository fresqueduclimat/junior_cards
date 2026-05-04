<template>
    <CardBase :title="$t('V2C14L0')" :content="$t('V2C14L1')" :card-number="14" :card-number-front="4" :background-front-image="'C14.png'" :background-back-image="'C14-back.png'">
        <template v-slot:back-content>
            <div id="card14-back-label1" class="label black set-one">
                <p id="card14-back-text1" class="font-medium">{{ $t('V2C0L0') + ' ' + "1"}}</p>
            </div>
            <div class="horizontal-center vertical-center label back-set-container-one">

                <p class="label font-medium card-number black">14</p>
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
.position-back-card14 {
    /* border: solid red 0.5px; */
    top: calc(155px * var(--scale-factor-height));
    left: calc(93px * var(--scale-factor-width));
    width: calc(400px * var(--scale-factor-width));
    height: calc(90px * var(--scale-factor-height));
    text-align: center;
}
</style>
