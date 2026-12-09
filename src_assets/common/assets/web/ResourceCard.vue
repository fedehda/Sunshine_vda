<template>
    <div class="card p-2 mt-4">
        <div class="card-body">
            <h2 class="h4 mb-2">{{ $t('resource_card.resources') }}</h2>
            <p class="text-body-secondary mb-3">{{ $t('resource_card.resources_desc') }}</p>
            <div class="d-flex flex-wrap gap-2">
                <a class="btn btn-outline-secondary" href="https://github.com/fedehda/Sunshine_vda/discussions" target="_blank">
                    <i class="fab fa-fw fa-github"></i> {{ $t('resource_card.github_discussions') }}</a>
                <a class="btn btn-outline-secondary" href="https://github.com/fedehda/Sunshine_vda#readme" target="_blank">
                    <i class="fab fa-fw fa-github"></i> {{ $t('resource_card.github_wiki') }}</a>
                <a class="btn btn-outline-secondary" href="https://github.com/ClassicOldSong/Apollo/wiki/Stuttering-Clinic" target="_blank">
                    <i class="fab fa-fw fa-github"></i> {{ $t('resource_card.github_stuttering_clinic') }}</a>
            </div>
        </div>
    </div>
    <!-- Legal -->
    <div class="card p-2 mt-4">
        <div class="card-body">
            <h2 class="h4 mb-2">{{ $t('resource_card.legal') }}</h2>
            <p class="text-body-secondary mb-3">{{ $t('resource_card.legal_desc') }}</p>
            <div class="d-flex flex-wrap gap-2">
                <a class="btn btn-outline-danger" href="https://github.com/fedehda/Sunshine_vda/blob/master/LICENSE"
                    target="_blank">
                    <i class="fas fa-fw fa-file-alt"></i> {{ $t('resource_card.license') }}</a>
                <a class="btn btn-outline-danger" href="https://github.com/fedehda/Sunshine_vda/blob/master/NOTICE"
                    target="_blank">
                    <i class="fas fa-fw fa-exclamation"></i> {{ $t('resource_card.third_party_notice') }}</a>
            </div>
        </div>
    </div>
</template>
