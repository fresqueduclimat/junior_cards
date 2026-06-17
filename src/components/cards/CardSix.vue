<template>
    <CardBase :title="$t('V2C6L0')" :content="$t('V2C6L1')" :card-number="6" :card-number-front="1" :background-front-image="'C6.png'" :background-back-image="'C6-back.png'">
        <template v-slot:back-content>
            <div id="card6-back-label1" class="label set-two">
                <p id="card6-back-text1" class="font-medium">{{ $t('V2C0L0') + ' ' + "2"}}</p>
            </div>
            <div class="horizontal-center vertical-center label back-set-container-two">
                <p class="label font-medium card-number black">6</p>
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
.position-back-card6 {
    /* border: solid red 0.5px; */
    top: calc(123px * var(--scale-factor-height));
    left: calc(126px * var(--scale-factor-width));
    width: calc(346px * var(--scale-factor-width));
    height: calc(134px * var(--scale-factor-height));
    text-align: center;
}
</style>
