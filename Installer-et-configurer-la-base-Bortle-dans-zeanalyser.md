<html>
<body>
<!--StartFragment--><h1 data-start="0" data-end="67">Wiki — Installer et configurer la base Bortle dans <strong data-start="53" data-end="67">zeanalyser</strong></h1>
<h2 data-start="69" data-end="102">1. Pourquoi un raster Bortle ?</h2>
<p data-start="104" data-end="233">Le classement Bortle permet d’évaluer la noirceur d’un ciel nocturne.<br data-start="173" data-end="176">
En lui associant chaque image FITS, <strong data-start="212" data-end="226">zeanalyser</strong> peut :</p>
<ul data-start="235" data-end="437">
<li data-start="235" data-end="295">
<p data-start="237" data-end="295">trier vos prises de vue par qualité de ciel dès l’import ;</p>
</li>
<li data-start="296" data-end="376">
<p data-start="298" data-end="376">ajuster automatiquement les seuils de rejet (SNR, FWHM…) en fonction du site ;</p>
</li>
<li data-start="377" data-end="437">
<p data-start="379" data-end="437">produire des statistiques comparables entre observatoires.</p>
</li>
</ul>
<h2 data-start="439" data-end="482">2. Présentation rapide du jeu de données</h2>
<div class="_tableContainer_80l1q_1"><div tabindex="-1" class="_tableWrapper_80l1q_14 group flex w-fit flex-col-reverse">
Nom du fichier | Format | Taille | Résolution | Année | Source
-- | -- | -- | -- | -- | --
World_Atlas_2015.tif | GeoTIFF | ≈ 2,9 Go | 30 ″/pixel | 2015 | Falchi et al., GFZ Data Services dataservices.gfz-potsdam.de
World_Atlas_2015.tpk | Tile Package (ArcGIS) | ≈ 330 Mo | variable | 2015 | Idem

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button aria-label="Copier le tableau" class="hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="icon"><path d="M12.668 10.667C12.668 9.95614 12.668 9.46258 12.6367 9.0791C12.6137 8.79732 12.5758 8.60761 12.5244 8.46387L12.4688 8.33399C12.3148 8.03193 12.0803 7.77885 11.793 7.60254L11.666 7.53125C11.508 7.45087 11.2963 7.39395 10.9209 7.36328C10.5374 7.33197 10.0439 7.33203 9.33301 7.33203H6.5C5.78896 7.33203 5.29563 7.33195 4.91211 7.36328C4.63016 7.38632 4.44065 7.42413 4.29688 7.47559L4.16699 7.53125C3.86488 7.68518 3.61186 7.9196 3.43555 8.20703L3.36524 8.33399C3.28478 8.49198 3.22795 8.70352 3.19727 9.0791C3.16595 9.46259 3.16504 9.95611 3.16504 10.667V13.5C3.16504 14.211 3.16593 14.7044 3.19727 15.0879C3.22797 15.4636 3.28473 15.675 3.36524 15.833L3.43555 15.959C3.61186 16.2466 3.86474 16.4807 4.16699 16.6348L4.29688 16.6914C4.44063 16.7428 4.63025 16.7797 4.91211 16.8027C5.29563 16.8341 5.78896 16.835 6.5 16.835H9.33301C10.0439 16.835 10.5374 16.8341 10.9209 16.8027C11.2965 16.772 11.508 16.7152 11.666 16.6348L11.793 16.5645C12.0804 16.3881 12.3148 16.1351 12.4688 15.833L12.5244 15.7031C12.5759 15.5594 12.6137 15.3698 12.6367 15.0879C12.6681 14.7044 12.668 14.211 12.668 13.5V10.667ZM13.998 12.665C14.4528 12.6634 14.8011 12.6602 15.0879 12.6367C15.4635 12.606 15.675 12.5492 15.833 12.4688L15.959 12.3975C16.2466 12.2211 16.4808 11.9682 16.6348 11.666L16.6914 11.5361C16.7428 11.3924 16.7797 11.2026 16.8027 10.9209C16.8341 10.5374 16.835 10.0439 16.835 9.33301V6.5C16.835 5.78896 16.8341 5.29563 16.8027 4.91211C16.7797 4.63025 16.7428 4.44063 16.6914 4.29688L16.6348 4.16699C16.4807 3.86474 16.2466 3.61186 15.959 3.43555L15.833 3.36524C15.675 3.28473 15.4636 3.22797 15.0879 3.19727C14.7044 3.16593 14.211 3.16504 13.5 3.16504H10.667C9.9561 3.16504 9.46259 3.16595 9.0791 3.19727C8.79739 3.22028 8.6076 3.2572 8.46387 3.30859L8.33399 3.36524C8.03176 3.51923 7.77886 3.75343 7.60254 4.04102L7.53125 4.16699C7.4508 4.32498 7.39397 4.53655 7.36328 4.91211C7.33985 5.19893 7.33562 5.54719 7.33399 6.00195H9.33301C10.022 6.00195 10.5791 6.00131 11.0293 6.03809C11.4873 6.07551 11.8937 6.15471 12.2705 6.34668L12.4883 6.46875C12.984 6.7728 13.3878 7.20854 13.6533 7.72949L13.7197 7.87207C13.8642 8.20859 13.9292 8.56974 13.9619 8.9707C13.9987 9.42092 13.998 9.97799 13.998 10.667V12.665ZM18.165 9.33301C18.165 10.022 18.1657 10.5791 18.1289 11.0293C18.0961 11.4302 18.0311 11.7914 17.8867 12.1279L17.8203 12.2705C17.5549 12.7914 17.1509 13.2272 16.6553 13.5313L16.4365 13.6533C16.0599 13.8452 15.6541 13.9245 15.1963 13.9619C14.8593 13.9895 14.4624 13.9935 13.9951 13.9951C13.9935 14.4624 13.9895 14.8593 13.9619 15.1963C13.9292 15.597 13.864 15.9576 13.7197 16.2939L13.6533 16.4365C13.3878 16.9576 12.9841 17.3941 12.4883 17.6982L12.2705 17.8203C11.8937 18.0123 11.4873 18.0915 11.0293 18.1289C10.5791 18.1657 10.022 18.165 9.33301 18.165H6.5C5.81091 18.165 5.25395 18.1657 4.80371 18.1289C4.40306 18.0962 4.04235 18.031 3.70606 17.8867L3.56348 17.8203C3.04244 17.5548 2.60585 17.151 2.30176 16.6553L2.17969 16.4365C1.98788 16.0599 1.90851 15.6541 1.87109 15.1963C1.83431 14.746 1.83496 14.1891 1.83496 13.5V10.667C1.83496 9.978 1.83432 9.42091 1.87109 8.9707C1.90851 8.5127 1.98772 8.10625 2.17969 7.72949L2.30176 7.51172C2.60586 7.0159 3.04236 6.6122 3.56348 6.34668L3.70606 6.28027C4.04237 6.136 4.40303 6.07083 4.80371 6.03809C5.14051 6.01057 5.53708 6.00551 6.00391 6.00391C6.00551 5.53708 6.01057 5.14051 6.03809 4.80371C6.0755 4.34588 6.15483 3.94012 6.34668 3.56348L6.46875 3.34473C6.77282 2.84912 7.20856 2.44514 7.72949 2.17969L7.87207 2.11328C8.20855 1.96886 8.56979 1.90385 8.9707 1.87109C9.42091 1.83432 9.978 1.83496 10.667 1.83496H13.5C14.1891 1.83496 14.746 1.83431 15.1963 1.87109C15.6541 1.90851 16.0599 1.98788 16.4365 2.17969L16.6553 2.30176C17.151 2.60585 17.5548 3.04244 17.8203 3.56348L17.8867 3.70606C18.031 4.04235 18.0962 4.40306 18.1289 4.80371C18.1657 5.25395 18.165 5.81091 18.165 6.5V9.33301Z"></path></svg></button></span></div></div></div></div>
<hr data-start="3855" data-end="3858">
<h2 data-start="3860" data-end="3884">8. Licence &amp; citation</h2>
<p data-start="3886" data-end="3965">Le jeu de données est distribué sous <strong data-start="3923" data-end="3939">CC BY-NC 4.0</strong>.<br data-start="3940" data-end="3943">
Citez impérativement :</p>
<blockquote data-start="3967" data-end="4117">
<p data-start="3969" data-end="4117">Falchi F. et al. (2016) – <em data-start="3995" data-end="4066">Supplement to: The New World Atlas of Artificial Night Sky Brightness</em>, GFZ Data Services, DOI : 10.5880/GFZ.1.4.2016.001</p>
</blockquote>
<hr data-start="4119" data-end="4122">
<h2 data-start="4124" data-end="4160">9. Annexe : script de test rapide</h2>
<pre class="overflow-visible!" data-start="4162" data-end="4517"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary select-none rounded-t-2xl">python</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none py-1" aria-label="Copier"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M12.668 10.667C12.668 9.95614 12.668 9.46258 12.6367 9.0791C12.6137 8.79732 12.5758 8.60761 12.5244 8.46387L12.4688 8.33399C12.3148 8.03193 12.0803 7.77885 11.793 7.60254L11.666 7.53125C11.508 7.45087 11.2963 7.39395 10.9209 7.36328C10.5374 7.33197 10.0439 7.33203 9.33301 7.33203H6.5C5.78896 7.33203 5.29563 7.33195 4.91211 7.36328C4.63016 7.38632 4.44065 7.42413 4.29688 7.47559L4.16699 7.53125C3.86488 7.68518 3.61186 7.9196 3.43555 8.20703L3.36524 8.33399C3.28478 8.49198 3.22795 8.70352 3.19727 9.0791C3.16595 9.46259 3.16504 9.95611 3.16504 10.667V13.5C3.16504 14.211 3.16593 14.7044 3.19727 15.0879C3.22797 15.4636 3.28473 15.675 3.36524 15.833L3.43555 15.959C3.61186 16.2466 3.86474 16.4807 4.16699 16.6348L4.29688 16.6914C4.44063 16.7428 4.63025 16.7797 4.91211 16.8027C5.29563 16.8341 5.78896 16.835 6.5 16.835H9.33301C10.0439 16.835 10.5374 16.8341 10.9209 16.8027C11.2965 16.772 11.508 16.7152 11.666 16.6348L11.793 16.5645C12.0804 16.3881 12.3148 16.1351 12.4688 15.833L12.5244 15.7031C12.5759 15.5594 12.6137 15.3698 12.6367 15.0879C12.6681 14.7044 12.668 14.211 12.668 13.5V10.667ZM13.998 12.665C14.4528 12.6634 14.8011 12.6602 15.0879 12.6367C15.4635 12.606 15.675 12.5492 15.833 12.4688L15.959 12.3975C16.2466 12.2211 16.4808 11.9682 16.6348 11.666L16.6914 11.5361C16.7428 11.3924 16.7797 11.2026 16.8027 10.9209C16.8341 10.5374 16.835 10.0439 16.835 9.33301V6.5C16.835 5.78896 16.8341 5.29563 16.8027 4.91211C16.7797 4.63025 16.7428 4.44063 16.6914 4.29688L16.6348 4.16699C16.4807 3.86474 16.2466 3.61186 15.959 3.43555L15.833 3.36524C15.675 3.28473 15.4636 3.22797 15.0879 3.19727C14.7044 3.16593 14.211 3.16504 13.5 3.16504H10.667C9.9561 3.16504 9.46259 3.16595 9.0791 3.19727C8.79739 3.22028 8.6076 3.2572 8.46387 3.30859L8.33399 3.36524C8.03176 3.51923 7.77886 3.75343 7.60254 4.04102L7.53125 4.16699C7.4508 4.32498 7.39397 4.53655 7.36328 4.91211C7.33985 5.19893 7.33562 5.54719 7.33399 6.00195H9.33301C10.022 6.00195 10.5791 6.00131 11.0293 6.03809C11.4873 6.07551 11.8937 6.15471 12.2705 6.34668L12.4883 6.46875C12.984 6.7728 13.3878 7.20854 13.6533 7.72949L13.7197 7.87207C13.8642 8.20859 13.9292 8.56974 13.9619 8.9707C13.9987 9.42092 13.998 9.97799 13.998 10.667V12.665ZM18.165 9.33301C18.165 10.022 18.1657 10.5791 18.1289 11.0293C18.0961 11.4302 18.0311 11.7914 17.8867 12.1279L17.8203 12.2705C17.5549 12.7914 17.1509 13.2272 16.6553 13.5313L16.4365 13.6533C16.0599 13.8452 15.6541 13.9245 15.1963 13.9619C14.8593 13.9895 14.4624 13.9935 13.9951 13.9951C13.9935 14.4624 13.9895 14.8593 13.9619 15.1963C13.9292 15.597 13.864 15.9576 13.7197 16.2939L13.6533 16.4365C13.3878 16.9576 12.9841 17.3941 12.4883 17.6982L12.2705 17.8203C11.8937 18.0123 11.4873 18.0915 11.0293 18.1289C10.5791 18.1657 10.022 18.165 9.33301 18.165H6.5C5.81091 18.165 5.25395 18.1657 4.80371 18.1289C4.40306 18.0962 4.04235 18.031 3.70606 17.8867L3.56348 17.8203C3.04244 17.5548 2.60585 17.151 2.30176 16.6553L2.17969 16.4365C1.98788 16.0599 1.90851 15.6541 1.87109 15.1963C1.83431 14.746 1.83496 14.1891 1.83496 13.5V10.667C1.83496 9.978 1.83432 9.42091 1.87109 8.9707C1.90851 8.5127 1.98772 8.10625 2.17969 7.72949L2.30176 7.51172C2.60586 7.0159 3.04236 6.6122 3.56348 6.34668L3.70606 6.28027C4.04237 6.136 4.40303 6.07083 4.80371 6.03809C5.14051 6.01057 5.53708 6.00551 6.00391 6.00391C6.00551 5.53708 6.01057 5.14051 6.03809 4.80371C6.0755 4.34588 6.15483 3.94012 6.34668 3.56348L6.46875 3.34473C6.77282 2.84912 7.20856 2.44514 7.72949 2.17969L7.87207 2.11328C8.20855 1.96886 8.56979 1.90385 8.9707 1.87109C9.42091 1.83432 9.978 1.83496 10.667 1.83496H13.5C14.1891 1.83496 14.746 1.83431 15.1963 1.87109C15.6541 1.90851 16.0599 1.98788 16.4365 2.17969L16.6553 2.30176C17.151 2.60585 17.5548 3.04244 17.8203 3.56348L17.8867 3.70606C18.031 4.04235 18.0962 4.40306 18.1289 4.80371C18.1657 5.25395 18.165 5.81091 18.165 6.5V9.33301Z"></path></svg>Copier</button><span class="" data-state="closed"><button class="flex items-center gap-1 py-1 select-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M12.0303 4.11328C13.4406 2.70317 15.7275 2.70305 17.1377 4.11328C18.5474 5.52355 18.5476 7.81057 17.1377 9.2207L10.8457 15.5117C10.522 15.8354 10.2868 16.0723 10.0547 16.2627L9.82031 16.4395C9.61539 16.5794 9.39783 16.7003 9.1709 16.7998L8.94141 16.8916C8.75976 16.9582 8.57206 17.0072 8.35547 17.0518L7.59082 17.1865L5.19727 17.5859C5.05455 17.6097 4.90286 17.6358 4.77441 17.6455C4.67576 17.653 4.54196 17.6555 4.39648 17.6201L4.24707 17.5703C4.02415 17.4746 3.84119 17.3068 3.72559 17.0957L3.67969 17.0029C3.59322 16.8013 3.59553 16.6073 3.60547 16.4756C3.61519 16.3473 3.6403 16.1963 3.66406 16.0537L4.06348 13.6602C4.1638 13.0582 4.22517 12.6732 4.3584 12.3096L4.45117 12.0791C4.55073 11.8521 4.67152 11.6346 4.81152 11.4297L4.9873 11.1953C5.17772 10.9632 5.4146 10.728 5.73828 10.4043L12.0303 4.11328ZM6.67871 11.3447C6.32926 11.6942 6.14542 11.8803 6.01953 12.0332L5.90918 12.1797C5.81574 12.3165 5.73539 12.4618 5.66895 12.6133L5.60742 12.7666C5.52668 12.9869 5.48332 13.229 5.375 13.8789L4.97656 16.2725L4.97559 16.2744H4.97852L7.37207 15.875L8.08887 15.749C8.25765 15.7147 8.37336 15.6839 8.4834 15.6436L8.63672 15.5811C8.78817 15.5146 8.93356 15.4342 9.07031 15.3408L9.2168 15.2305C9.36965 15.1046 9.55583 14.9207 9.90527 14.5713L14.8926 9.58301L11.666 6.35742L6.67871 11.3447ZM16.1963 5.05371C15.3054 4.16304 13.8616 4.16305 12.9707 5.05371L12.6074 5.41602L15.833 8.64258L16.1963 8.2793C17.0869 7.38845 17.0869 5.94456 16.1963 5.05371Z"></path><path d="M4.58301 1.7832C4.72589 1.7832 4.84877 1.88437 4.87695 2.02441C4.99384 2.60873 5.22432 3.11642 5.58398 3.50391C5.94115 3.88854 6.44253 4.172 7.13281 4.28711C7.27713 4.3114 7.38267 4.43665 7.38281 4.58301C7.38281 4.7295 7.27723 4.8546 7.13281 4.87891C6.44249 4.99401 5.94116 5.27746 5.58398 5.66211C5.26908 6.00126 5.05404 6.43267 4.92676 6.92676L4.87695 7.1416C4.84891 7.28183 4.72601 7.38281 4.58301 7.38281C4.44013 7.38267 4.31709 7.28173 4.28906 7.1416C4.17212 6.55728 3.94179 6.04956 3.58203 5.66211C3.22483 5.27757 2.72347 4.99395 2.0332 4.87891C1.88897 4.85446 1.7832 4.72938 1.7832 4.58301C1.78335 4.43673 1.88902 4.3115 2.0332 4.28711C2.72366 4.17203 3.22481 3.88861 3.58203 3.50391C3.94186 3.11638 4.17214 2.60888 4.28906 2.02441L4.30371 1.97363C4.34801 1.86052 4.45804 1.78333 4.58301 1.7832Z"></path></svg>Modifier</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span><span class="hljs-keyword">import</span></span><span> rasterio, numpy </span><span><span class="hljs-keyword">as</span></span><span> np
</span><span><span class="hljs-keyword">from</span></span><span> bortle_utils </span><span><span class="hljs-keyword">import</span></span><span> sqm_to_bortle

path = </span><span><span class="hljs-string">"/chemin/vers/World_Atlas_2015.tif"</span></span><span>
</span><span><span class="hljs-keyword">with</span></span><span> rasterio.</span><span><span class="hljs-built_in">open</span></span><span>(path) </span><span><span class="hljs-keyword">as</span></span><span> src:
    </span><span><span class="hljs-comment"># exemple : Observatoire du Pic du Midi (42.937 N, 0.142 E)</span></span><span>
    </span><span><span class="hljs-keyword">for</span></span><span> val </span><span><span class="hljs-keyword">in</span></span><span> src.sample([(</span><span><span class="hljs-number">0.142</span></span><span>, </span><span><span class="hljs-number">42.937</span></span><span>)]):
        sqm = val[</span><span><span class="hljs-number">0</span></span><span>]
        </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">f"SQM = <span class="hljs-subst">{sqm:<span class="hljs-number">.2</span></span></span></span><span>f}  ⇒  Bortle </span><span><span class="hljs-subst">{sqm_to_bortle(sqm)}</span></span><span>")
</span></span></code></div></div></pre>
<!--EndFragment-->
</body>
</html>Wiki — Installer et configurer la base Bortle dans zeanalyser
1. Pourquoi un raster Bortle ?
Le classement Bortle permet d’évaluer la noirceur d’un ciel nocturne.
En lui associant chaque image FITS, zeanalyser peut :

trier vos prises de vue par qualité de ciel dès l’import ;

ajuster automatiquement les seuils de rejet (SNR, FWHM…) en fonction du site ;

produire des statistiques comparables entre observatoires.

2. Présentation rapide du jeu de données
Nom du fichier	Format	Taille	Résolution	Année	Source
World_Atlas_2015.tif	GeoTIFF	≈ 2,9 Go	30 ″/pixel	2015	Falchi et al., GFZ Data Services 
[dataservices.gfz-potsdam.de](https://dataservices.gfz-potsdam.de/contact/showshort.php?contactform=&id=escidoc%3A1541893&utm_source=chatgpt.com)
World_Atlas_2015.tpk	Tile Package (ArcGIS)	≈ 330 Mo	variable	2015	Idem

Remarque – Seul le GeoTIFF est requis par zeanalyser ; le .tpk sert à une prévisualisation rapide dans les SIG/ArcGIS.

3. Télécharger le GeoTIFF
Ouvrir la page de la base
https://dataservices.gfz-potsdam.de/contact/showshort.php?id=escidoc%3A1541893

Demander l’accès
Cliquez sur “Request file / Daten anfordern” (ou “Data request form”).
Remplissez le formulaire (nom, e-mail professionnel, usage scientifique, etc.).

Recevoir le courriel de validation
Le GFZ vous envoie un identifiant FTP temporaire (24-48 h).

Récupérer le fichier

bash
Copier
Modifier
# via wget :
wget --continue --user=<login> ftp://ftp.gfz-potsdam.de/.../World_Atlas_2015.tif
# ou avec FileZilla / Cyberduck si vous préférez une interface graphique
Le débit peut être limité ; prévoyez ~ 10 min en fibre ou ~ 1 h 30 en ADSL.

Vérifier l’intégrité (facultatif)

bash
Copier
Modifier
sha256sum World_Atlas_2015.tif
# → cf. somme fournie dans l’e-mail GFZ
4. Placer ou déclarer le raster dans zeanalyser
Emplacement par défaut
Créez (au besoin) le dossier :

bash
Copier
Modifier
mkdir -p ~/ZeData/bortle/
Copiez World_Atlas_2015.tif dans ce dossier.

zeanalyser chargera automatiquement ce chemin lors du premier lancement si le fichier est présent.

Définir un chemin personnalisé
Lancez l’outil Analyse d’images.

Onglet Configuration générale → section Base Bortle :

cochez « Utiliser la base Bortle » ;

cliquez sur “Parcourir” et sélectionnez World_Atlas_2015.tif.

Validez ; le chemin est mémorisé dans ~/.zeanalyser_gui_config.json.

Variable d’environnement (option avancée)
bash
Copier
Modifier
export BORTLE_RASTER_PATH="/chemin/vers/World_Atlas_2015.tif"
python main_stacking_script.py
La variable a priorité sur le fichier de configuration.

5. Changer ou gérer plusieurs rasters
Situation	Comportement de l’application
Vous chargez un raster 2023 pendant qu’un 2015 est déjà connu	Une boîte de dialogue s’ouvre ; sélectionnez la version à utiliser pour la session.
Vous souhaitez alterner régulièrement	Activez « Utiliser la base Bortle », changez le chemin, puis Enregistrer.

6. Astuce GUI : vérifier l’impact du Bortle
Dans Analyse → Visualiser les résultats, activez le filtre Bortle n à gauche pour comparer vos statistiques (SNR, FWHM…) entre un ciel de classe 2 et un ciel de classe 6, par exemple.

7. Dépannage
Problème	Solution
« Raster cannot be opened »	Vérifiez que rasterio est installé (pip install rasterio) et que le chemin est correct.
« Coordinates outside raster bounds »	Assurez-vous que vos images contiennent bien SITELAT / SITELONG valides (WGS-84).
Le téléchargement FTP échoue	Reprenez la procédure ; les identifiants expirent après quelques jours.

8. Licence & citation
Le jeu de données est distribué sous CC BY-NC 4.0.
Citez impérativement :

Falchi F. et al. (2016) – Supplement to: The New World Atlas of Artificial Night Sky Brightness, GFZ Data Services, DOI : 10.5880/GFZ.1.4.2016.001

9. Annexe : script de test rapide
python
Copier
Modifier
import rasterio, numpy as np
from bortle_utils import sqm_to_bortle

path = "/chemin/vers/World_Atlas_2015.tif"
with rasterio.open(path) as src:
    # exemple : Observatoire du Pic du Midi (42.937 N, 0.142 E)
    for val in src.sample([(0.142, 42.937)]):
        sqm = val[0]
        print(f"SQM = {sqm:.2f}  ⇒  Bortle {sqm_to_bortle(sqm)}")