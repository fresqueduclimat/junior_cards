<template>
    <CardBase :title="$t('V2C20L0')" :content="$t('V2C20L1')" :card-number="20" :card-number-front="21" :background-front-image="'C20.png'" :background-back-image="'C20-back.png'">
        <template v-slot:back-content>
            <div id="card20-back-label1" class="label set-three">
                <p id="card20-back-text1" class="font-medium">{{ $t('V2C0L0') + ' ' + "3"}}</p>
            </div>
            <div class="horizontal-center vertical-center label back-set-container-three">

                <p class="label font-medium card-number black">20</p>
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

.position-back-card20 {
    /* border: solid red 0.5px; */
    top: calc(101px * var(--scale-factor-height));
    left: calc(174px * var(--scale-factor-width));
    width: calc(248px * var(--scale-factor-width));
    height: calc(176px * var(--scale-factor-height));
    text-align: center;
}
</style>
