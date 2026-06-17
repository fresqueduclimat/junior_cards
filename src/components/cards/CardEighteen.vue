<template>
    <CardBase :title="$t('V2C18L0')" :content="$t('V2C18L1')" :card-number="18" :background-front-image="'C18.png'" :background-back-image="'C18-back.png'">
        <template v-slot:back-content>
            <div id="card18-back-label1" class="label set-three">
                <p id="card18-back-text1" class="font-medium">{{ $t('V2C0L0') + ' ' + "3"}}</p>
            </div>
            <div class="horizontal-center vertical-center label back-set-container-three">
                <p class="label font-medium card-number black">18</p>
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
.position-back-card18 {
    /* border: solid red 0.5px; */
    top: calc(205px * var(--scale-factor-height));
    left: calc(85px * var(--scale-factor-width));
    width: calc(422px * var(--scale-factor-width));
    height: calc(99px * var(--scale-factor-height));
    text-align: center;
}

.position-back-card18 p {
    color: white;
}
</style>
