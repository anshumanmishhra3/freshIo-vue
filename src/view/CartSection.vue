<template>
    <NavBar />
    <div class="container mx-auto p-4">
        <!-- Page Title -->
        <div class="text-center mb-6">
            <h2 class="text-3xl font-bold text-gray-800">Your Cart</h2>
        </div>

        <div class="relative" v-if="!item.items[userId] || item.items[userId].length === 0">
            <router-link :to="'/'" class="absolute top-4 left-4">
                <button
                    class="bg-green-600 hover:bg-green-700 cursor-pointer text-white font-semibold px-4 py-2 rounded-md flex items-center gap-2">
                    <i class="fas fa-shopping-cart"></i>
                    Shop Now
                </button>
            </router-link>
            <EmptyCart />
        </div>

        <!-- Main Content Grid -->
        <div v-else class="flex flex-col sm:flex-row gap-6">
            <!-- Left: Cart Items -->
            <div class="w-full sm:w-2/3">
                <div v-for="product in item.items[userId]" :key="product.id" class="mb-4">
                    <div class="flex flex-col sm:flex-row sm:items-center gap-4 p-4 bg-white rounded-lg shadow-md">
                        <!-- Image -->
                        <div class="flex-shrink-0 mx-auto sm:mx-0">
                            <img :src="product.image" alt="Item Image" class="w-24 h-24 object-cover rounded-md" />
                        </div>

                        <!-- Product Info -->
                        <div class="flex-1 text-center sm:text-left">
                            <p class="text-lg font-semibold text-gray-700">
                                {{ product.title }}
                            </p>
                            <p class="text-sm text-gray-500">
                                Price: ${{ product.price.toFixed(2) }}
                            </p>

                            <!-- Quantity Controls -->
                            <div class="flex justify-center sm:justify-start items-center mt-2">
                                <button
                                    class="px-3 py-1 bg-gray-200 hover:bg-gray-400 cursor-pointer rounded-md text-gray-700 text-sm"
                                    @click="item.decreaseQty(product)">
                                    -
                                </button>
                                <span class="mx-2 text-lg text-black">{{ product.quantity }}</span>
                                <button
                                    class="px-3 py-1 bg-gray-200 hover:bg-gray-400 cursor-pointer rounded-md text-gray-700 text-sm"
                                    @click="item.increaseQty(product)">
                                    +
                                </button>

                                <button
                                    class="text-red-500 cursor-pointer hover:text-red-600 text-base transition ml-[1rem]"
                                    @click="item.removeItem(product)">
                                    <i class="fas fa-trash-alt"></i>
                                </button>
                            </div>
                        </div>
                        <!-- Total for item -->
                        <div class="text-center sm:text-right font-semibold text-gray-700">
                            ${{ (product.price * product.quantity).toFixed(2) }}
                        </div>
                    </div>
                </div>
            </div>

            <!-- Right: Summary -->
            <div class="w-full sm:w-1/3">
                <!-- Summary Box -->
                <div class="bg-white p-6 rounded-lg shadow-md space-y-4 top-6">
                    <h3 class="text-xl font-bold text-gray-800 mb-2">Order Summary</h3>

                    <div class="flex justify-between">
                        <p class="text-gray-700">Subtotal</p>
                        <p>${{ subtotal.toFixed(2) }}</p>
                    </div>
                    <div class="flex justify-between">
                        <p class="text-gray-700">Tax ({{ taxRate * 100 }}%)</p>
                        <p>${{ taxAmount.toFixed(2) }}</p>
                    </div>
                    <div class="flex justify-between">
                        <p class="text-gray-700">Discount</p>
                        <p class="text-red-500">- ${{ discount.toFixed(2) }}</p>
                    </div>

                    <hr />

                    <div class="flex justify-between text-lg font-semibold">
                        <p>Total</p>
                        <p>${{ total.toFixed(2) }}</p>
                    </div>
                </div>

                <!-- Coupon Section -->
                <div class="mt-4 flex flex-col sm:flex-row items-center gap-3">
                    <input type="text" placeholder="Enter coupon code"
                        class="w-full sm:w-48 p-2 border border-gray-300 rounded-md" v-model="couponInput" />
                    <button class="px-2 py-2 cursor-pointer bg-red-500 text-white text-sm rounded-md hover:bg-red-600 transition"
                        @click="applyCoupon">
                        Apply Coupon
                    </button>
                </div>

                <!-- Checkout Button -->
                <div class="mt-4 text-center">
                    <button
                        class="px-5 sm:px-2 py-3 w-fit bg-blue-500 text-white font-semibold rounded-md text-base hover:bg-blue-600 cursor-pointer transition">
                        Checkout
                    </button>
                </div>
            </div>
        </div>
    </div>
    <Footer />
</template>

<script setup>
import NavBar from '../components/NavBar.vue'
import Footer from '../components/Footer.vue'
import { productStore } from '../store/cart'
import { ref, computed } from 'vue'
import { authStore } from '../store/auth'
import { toast } from 'vue3-toastify'
import EmptyCart from '../components/EmptyCart.vue'

let couponInput = ref('')
let discount = ref(0)
let item = productStore()
const auth = authStore()
const userId = auth.user?.id

const taxRate = 0.1

const subtotal = computed(() => item.totalCount)

const taxAmount = computed(() => subtotal.value * taxRate)

const total = computed(() => {
    return subtotal.value + taxAmount.value - discount.value;
})

function applyCoupon() {
    const code = couponInput.value.trim().toUpperCase();

    console.log("hello from invalid coupon")
    if (subtotal.value < 0) {
        toast.error("Add Some items");
        return;
    }

    else if (subtotal.value > 0 && code === 'SAVE10') {
        if (subtotal.value <= 12) {
            toast.error("Can't add coupon on less than '$10'")
            return;
        } else {
            console.log(subtotal.value)

            discount.value = 10
            toast.success('Discount Applied: $10 off')
        }
    } else {
        discount.value = 0
        toast.error('Invalid Coupon Code')
    }
    couponInput.value = ''
}
</script>
