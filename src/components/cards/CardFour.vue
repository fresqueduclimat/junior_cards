<template>
    <CardBase :title="$t('V2C4L0')" :content="$t('V2C4L1')" :card-number="4" :background-front-image="'C4.png'" :background-back-image="'C4-back.png'">
        <template v-slot:back-content>
            <div id="card4-back-label1" class="label set-one">
                <p id="card4-back-text1" class="font-medium">{{ $t('V2C0L0') + ' ' + "1"}}</p>
            </div>
            <div class="horizontal-center vertical-center label back-set-container-one">

                <p class="label font-medium card-number black">4</p>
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
.position-back-card4 {
    /* border: solid red 0.5px; */
    top: calc(189px * var(--scale-factor-height));
    left: calc(129px * var(--scale-factor-width));
    width: calc(340px * var(--scale-factor-width));
    height: calc(103px * var(--scale-factor-height));
    text-align: center;
}
</style>
