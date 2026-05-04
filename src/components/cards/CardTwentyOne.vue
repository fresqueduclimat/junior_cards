<template>
    <CardBase :title="$t('V2C21L0')" :content="$t('V2C21L1')" :card-number="21" :card-number-front="17" :background-front-image="'C21.png'" :background-back-image="'C21-back.png'">
        <template v-slot:back-content>
            <div id="card21-back-label1" class="label set-three">
                <p id="card21-back-text1" class="font-medium">{{ $t('V2C0L0') + ' ' + "3"}}</p>
            </div>
            <div class="horizontal-center vertical-center label back-set-container-three">

                <p class="label font-medium card-number black">21</p>
            </div>
            <div class="label logo-icon-container-three">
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
.position-back-card21 {
    /* border: solid red 0.5px; */
    top: calc(205px * var(--scale-factor-height));
    left: calc(89px * var(--scale-factor-width));
    width: calc(429px * var(--scale-factor-width));
    height: calc(81px * var(--scale-factor-height));
    text-align: center;
}
</style>
