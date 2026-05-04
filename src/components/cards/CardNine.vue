<template>
    <CardBase :title="$t('V2C9L0')" :content="$t('V2C9L1')" :card-number="9" :card-number-front="14" :background-front-image="'C9.png'" :background-back-image="'C9-back.png'">
        <template v-slot:back-content> 
            <div id="card9-back-label1" class="label set-two">
                <p id="card9-back-text1" class="font-medium">{{ $t('V2C0L0') + ' ' + "2"}}</p>
            </div>
            <div class="horizontal-center vertical-center label back-set-container-two">

                <p class="label font-medium card-number black">9</p>
            </div>
            <div class="label logo-icon-container-two">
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
.position-back-card9 {
    /* border: solid red 0.5px; */
    top: calc(131px * var(--scale-factor-height));
    left: calc(127px * var(--scale-factor-width));
    width: calc(337px * var(--scale-factor-width));
    height: calc(166px * var(--scale-factor-height));
    text-align: center;
}



</style>