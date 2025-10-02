<script setup lang="ts">
import Button from '@/components/ui/button/Button.vue';
import Input from '@/components/ui/input/Input.vue';
import Label from '@/components/ui/label/Label.vue';
import AppLayout from '@/layouts/AppLayout.vue';
import { type BreadcrumbItem } from '@/types';
import { Head, useForm } from '@inertiajs/vue3';

const form = useForm({
    name: '',
    price: '',
    description: '',
});

const handleSubmit = () => {
    // console.log(form);
    form.post(route('products.store'), {
        preserveScroll: true,
        onSuccess: () => {
            form.reset();
        },
    });
};

const breadcrumbs: BreadcrumbItem[] = [
    {
        title: 'Create Product',
        href: '/products',
    },
];
</script>

<!-- shadcn-vue.com -->

<template>
    <Head title="Create Product" />

    <AppLayout :breadcrumbs="breadcrumbs">
        <div class="p-4">
            <form class="w-8/12 space-y-4" @submit.prevent="handleSubmit()">
                <div class="space-y-2">
                    <Label for="Product name">Name</Label>
                    <Input type="text" v-model="form.name" placeholder="Name" />
                    <div class="text-sm text-red-600" v-if="form.errors.name">
                        {{ form.errors.name }}
                    </div>
                </div>
                <div class="space-y-2">
                    <Label for="price">Price</Label>
                    <Input
                        type="number"
                        v-model="form.price"
                        placeholder="Price"
                    />
                    <div class="text-sm text-red-600" v-if="form.errors.price">
                        {{ form.errors.price }}
                    </div>
                </div>

                <div class="space-y-2">
                    <Label for="description">Description</Label>
                    <Input
                        type="text"
                        v-model="form.description"
                        placeholder="Description"
                    />
                    <div
                        class="text-sm text-red-600"
                        v-if="form.errors.description"
                    >
                        {{ form.errors.description }}
                    </div>
                </div>
                <Button type="submit" :disabled="form.processing" >Add Product</Button>
            </form>
        </div>
    </AppLayout>
</template>
