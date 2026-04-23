<template>
    <div class="pages-setting">
        <!-- <h1 class="text-sky-500 text-3xl font-bold text-shadow-glow">首頁</h1> -->

        <img src="/top_mv01_pc.png" alt="首頁 Banner" class="w-full h-full object-cover" />

        <div id="AboutArea" class="container mx-auto py-20 px-4">
            <div class="mb-10">
                <h2 class="main-color text-center">スポーツについて</h2>
                <h1 class="text-4xl font-bold text-center">単なるゲーム以上の存在</h1>
            </div>

            <div class="justify-center items-center grid grid-cols-1 md:grid-cols-2 gap-10">
                <div class="flex flex-col items-center">
                    <img src="/3fd721e30_generated_cf31653c.png" alt="首頁 Banner" class="w-full h-full object-cover" />
                </div>

                <div class="flex flex-col">
                    <h1 class="text-2xl font-bold mb-3">
                        <span class="text-">チームワークと運動能力で</span><br />世界を一つにするスポーツ
                    </h1>
                    <p>
                        バレーボールは1895年、マサチューセッツ州ホリヨークにて、バスケットボールよりも身体的負担の少ないスポーツとしてウィリアム・G・モーガンによって考案されました。当初は「ミノネット」と呼ばれていましたが、瞬く間に進化を遂げ、今日私たちが知るスピーディーで刺激的な競技となりました。<br />
                        インドアコートから太陽の降り注ぐビーチまで、バレーボールは地球上で最も人気のあるスポーツの一つとなりました。爆発的なパワー、電光石火の反射神経、そして完璧な連携が求められるこの競技は、一つ一つのラリーが人間の身体能力を象徴する素晴らしいスペクタクル（壮観）となります。
                    </p>
                </div>
            </div>
        </div>
    </div>
</template>

<script lang="ts">
if (import.meta.client) {
    const time = new Data();
}

// function dd() {
//     if (import.meta.client) return "dd";
// }
</script>
<!-- <template>
    {{ time }}
</template> -->

<!-- CSS SSR 伺服器 => 組裝 API回來的資料跟HTML組合再一起，在傳給前台 12:00:00 前台 => 接收到伺服器的HTML以後 執行JS 12:00:01
水合作用 -->

<!-- js運用 -->
