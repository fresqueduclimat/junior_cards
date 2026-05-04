<template>
    <CardBase :title="$t('V2C23L0')" :content="$t('V2C23L1')" :card-number="23" :card-number-front="26" :background-front-image="'C23.png'" :background-back-image="'C23-back.png'">
        <template v-slot:back-content>
            <div id="card23-back-label1" class="label set-four">
                <p id="card23-back-text1" class="font-medium">{{ $t('V2C0L0') + ' ' + "4"}}</p>
            </div>
            <div class="horizontal-center vertical-center label back-set-container-four">

                <p class="label font-medium card-number black">23</p>
            </div>
            <div class="label logo-icon-container-four">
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

position-back-card26 {
    /* border: solid red 0.5px; */
    top: calc(155px * var(--scale-factor-height));
    left: calc(93px * var(--scale-factor-width));
    width: calc(400px * var(--scale-factor-width));
    height: calc(90px * var(--scale-factor-height));
    text-align: center;
}
</style>
