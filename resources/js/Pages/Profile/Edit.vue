<script setup>
import AdminLayout from '@/Layouts/ProfileLayout.vue';
import DeleteUserForm from './Partials/DeleteUserForm.vue';
import UpdatePasswordForm from './Partials/UpdatePasswordForm.vue';
import UpdateProfileInformationForm from './Partials/UpdateProfileInformationForm.vue';
import { Head } from '@inertiajs/vue3';

defineProps({
    mustVerifyEmail: {
        type: Boolean,
    },

    status: {
        type: String,
    },
});
</script>

<template>
    <Head title="Профиль" />

    <AdminLayout :auth="$attrs.auth">
        <div class="min-h-screen bg-gray-50 dark:bg-gray-900 py-8">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <!-- Header -->
                <div class="mb-8">
                    <h1 class="text-3xl font-bold text-gray-900 dark:text-white">
                        Профиль
                    </h1>
                    <p class="mt-2 text-sm text-gray-600 dark:text-gray-400">
                        Управление профилем и настройками аккаунта
                    </p>
                </div>

                <!-- Content Cards -->
                <div class="space-y-6">
                    <!-- Profile Information -->
                    <div class="bg-white dark:bg-gray-800 rounded-xl shadow-md border border-gray-200 dark:border-gray-700 p-6">
                        <div class="flex items-center mb-6">
                            <div class="flex-shrink-0 bg-gradient-to-br from-emerald-400 to-cyan-500 rounded-lg p-3">
                                <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"/>
                                </svg>
                            </div>
                            <div class="ml-4">
                                <h2 class="text-lg font-semibold text-gray-900 dark:text-white">
                                    Информация о профиле
                                </h2>
                                <p class="text-sm text-gray-500 dark:text-gray-400">
                                    Обновите данные вашего аккаунта
                                </p>
                            </div>
                        </div>
                        <UpdateProfileInformationForm
                            :must-verify-email="mustVerifyEmail"
                            :status="status"
                            class="max-w-xl"
                        />
                    </div>

                    <!-- Change Password -->
                    <div class="bg-white dark:bg-gray-800 rounded-xl shadow-md border border-gray-200 dark:border-gray-700 p-6">
                        <div class="flex items-center mb-6">
                            <div class="flex-shrink-0 bg-gradient-to-br from-amber-400 to-orange-500 rounded-lg p-3">
                                <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"/>
                                </svg>
                            </div>
                            <div class="ml-4">
                                <h2 class="text-lg font-semibold text-gray-900 dark:text-white">
                                    Смена пароля
                                </h2>
                                <p class="text-sm text-gray-500 dark:text-gray-400">
                                    Обновите пароль для безопасности аккаунта
                                </p>
                            </div>
                        </div>
                        <UpdatePasswordForm class="max-w-xl" />
                    </div>

                    <!-- Delete Account -->
                    <div class="bg-white dark:bg-gray-800 rounded-xl shadow-md border border-gray-200 dark:border-gray-700 p-6">
                        <div class="flex items-center mb-6">
                            <div class="flex-shrink-0 bg-gradient-to-br from-red-400 to-rose-500 rounded-lg p-3">
                                <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"/>
                                </svg>
                            </div>
                            <div class="ml-4">
                                <h2 class="text-lg font-semibold text-gray-900 dark:text-white">
                                    Удаление аккаунта
                                </h2>
                                <p class="text-sm text-gray-500 dark:text-gray-400">
                                    Безвозвратное удаление аккаунта и всех данных
                                </p>
                            </div>
                        </div>
                        <DeleteUserForm class="max-w-xl" />
                    </div>
                </div>
            </div>
        </div>
    </AdminLayout>
</template>
