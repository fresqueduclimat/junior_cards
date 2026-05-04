<template>
    <CardBase
        :title="$t('V2C1L0')"
        :content="$t('V2C1L1')"
        :card-number="1"
        :background-front-image="'C1.png'"
        :background-back-image="'C1-back.png'"
        back-label0-class="card1-back-label1-position">
    >
        <template v-slot:back-content>
            <div id="card1-back-label1" class="label black set-one">
                <p id="card1-back-text1" class="font-medium">{{$t('V2C0L0') + ' ' + '1'}}</p>
            </div>
            <div class="horizontal-center vertical-center label back-set-container-one">
                <p class="label font-medium card-number black">1</p>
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
.position-back-card1 {
    /* border: solid red 0.5px; */
    top: calc(155px * var(--scale-factor-height));
    left: calc(93px * var(--scale-factor-width));
    width: calc(400px * var(--scale-factor-width));
    height: calc(90px * var(--scale-factor-height));
    text-align: center;
}

</style>