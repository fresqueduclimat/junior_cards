<template>
    <CardBase :title="$t('V2C10L0')" :content="$t('V2C10L1')" :card-number="10" :card-number-front="7" :background-front-image="'C10.png'" :background-back-image="'C10-back.png'">
        <div id="card10-label1" class="horizontal-center label black card10-label1-position">
        </div>
        <template v-slot:back-content>
            <div id="card10-back-label1" class="label set-one">
                <p id="card10-back-text1" class="font-medium">{{ $t('V2C0L0') + ' ' + "1"}}</p>
            </div>
            <div class="horizontal-center vertical-center label back-set-container-one">

                <p class="label font-medium card-number black">10</p>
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

.position-back-card10 {
    /* border: solid red 0.5px; */
    top: calc(36px * var(--scale-factor-height));
    left: calc(75px * var(--scale-factor-width));
    width: calc(449px * var(--scale-factor-width));
    height: calc(105px * var(--scale-factor-height));
    text-align: center;
}

</style>