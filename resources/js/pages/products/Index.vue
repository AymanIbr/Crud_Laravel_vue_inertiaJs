<script setup lang="ts">
import { Alert, AlertDescription, AlertTitle } from '@/components/ui/alert';
import Button from '@/components/ui/button/Button.vue';
import {
    Table,
    TableBody,
    TableCaption,
    TableCell,
    TableHead,
    TableHeader,
    TableRow,
} from '@/components/ui/table';
import AppLayout from '@/layouts/AppLayout.vue';
import { type BreadcrumbItem } from '@/types';
import { Head, Link, usePage, router } from '@inertiajs/vue3';
import { Rocket } from 'lucide-vue-next';
const breadcrumbs: BreadcrumbItem[] = [
    {
        title: 'Products',
        href: route('product.create'),
    },
];

interface Product {
    id: number;
    name: string;
    price: number;
    description: string;
}
interface Props {
    products: Product[];
}
// Get props from Inertia
const props = defineProps<Props>();

const page = usePage();

const handleDelete = (id: number) => {
    if (confirm('Do You want delete a product?')) {
        router.delete(route('product.destroy', { id }));
    }
};
</script>
<!-- icon => https://lucide.dev/icons -->

<template>
    <Head title="Products" />

    <AppLayout :breadcrumbs="breadcrumbs">
        <div class="p-4">
            <div v-if="page.props.flash?.message" class="mb-4">
                <Alert class="bg-blue-100">
                    <Rocket class="h-4 w-4" />
                    <AlertTitle>Notifications!</AlertTitle>
                    <AlertDescription>
                        {{ page.props.flash.message }}
                    </AlertDescription>
                </Alert>
            </div>
        </div>
        <div class="p-3">
            <Link :href="route('product.create')">
                <Button>Create a Product</Button>
            </Link>
        </div>
        <div>
            <Table>
                <TableCaption>A list of your recent products.</TableCaption>
                <TableHeader>
                    <TableRow>
                        <TableHead class="w-[100px]"> ID </TableHead>
                        <TableHead>Name</TableHead>
                        <TableHead>Price</TableHead>
                        <TableHead>Description</TableHead>
                        <TableHead class="text-center"> Action </TableHead>
                    </TableRow>
                </TableHeader>
                <TableBody>
                    <TableRow
                        v-for="(product, i) in props.products"
                        :key="product.id"
                    >
                        <TableCell>{{ i + 1 }}</TableCell>
                        <TableCell class="font-medium">{{
                            product.name
                        }}</TableCell>
                        <TableCell>{{ product.price }}</TableCell>
                        <TableCell>{{ product.description }}</TableCell>
                        <TableCell class="text-center space-x-2">
                            <Link
                                :href="
                                    route('product.edit', { id: product.id })
                                "
                            >
                                <Button class="bg-slate-600">Edit</Button>
                            </Link>
                            <Button
                                class="bg-red-600"
                                @click="handleDelete(product.id)"
                                >Delete</Button
                            >
                        </TableCell>
                    </TableRow>
                </TableBody>
            </Table>
        </div>
    </AppLayout>
</template>
