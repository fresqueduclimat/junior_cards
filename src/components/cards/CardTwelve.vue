<template>
    <CardBase :title="$t('V2C12L0')" :content="$t('V2C12L1')" :card-number="12" :card-number-front="2" :background-front-image="'C12.png'" :background-back-image="'C12-back.png'">
        <template v-slot:back-content>
            <div id="card12-back-label1" class="label set-two">
                <p id="card12-back-text1" class="font-medium">{{ $t('V2C0L0') + ' ' + "2"}}</p>
            </div>
            <div class="horizontal-center vertical-center label back-set-container-two">
                <p class="label font-medium card-number black">12</p>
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

<!-- pour une résolution de 470x693 -->
<style>
.position-back-card12 {
    /* border: solid red 0.5px; */
    top: calc(150px * var(--scale-factor-height));
    left: calc(126px * var(--scale-factor-width));
    width: calc(335px * var(--scale-factor-width));
    height: calc(141px * var(--scale-factor-height));
    text-align: center;
}
</style>