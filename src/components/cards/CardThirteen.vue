<template>
    <CardBase :title="$t('V2C13L0')" :content="$t('V2C13L1')" :card-number="13" :card-number-front="18" :background-front-image="'C13.png'" :background-back-image="'C13-back.png'">
        <template v-slot:back-content>
            <div id="card13-back-label1" class="label set-three">
                <p id="card13-back-text1" class="font-medium">{{ $t('V2C0L0') + ' ' + "3"}}</p>
            </div>
            <div class="horizontal-center vertical-center label back-set-container-three">

                <p class="label font-medium card-number black">13</p>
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

<!-- pour une résolution de 470x693 -->
<style>
.position-back-card13 {
    /* border: solid red 0.5px; */
        top: calc(93px * var(--scale-factor-height));
    left: calc(128px * var(--scale-factor-width));
    width: calc(291px * var(--scale-factor-width));
    height: calc(117px * var(--scale-factor-height));
    text-align: center;
}
</style>
