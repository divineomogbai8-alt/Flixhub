<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MyFlix</title>
  <style>
    :root{--bg:#0f0f0f;--panel:#141414;--text:#f5f5f5;--muted:#b3b3b3;--accent:#e50914;--card:#1f1f1f;--shadow:rgba(0,0,0,.35);}
    *{box-sizing:border-box}
    html,body{margin:0;padding:0;background:var(--bg);color:var(--text);font-family:system-ui,-apple-system,Segoe UI,Roboto,Arial,Helvetica,sans-serif}
    a{color:inherit;text-decoration:none}
    header{position:sticky;top:0;z-index:10;background:linear-gradient(180deg,#000 0%,rgba(0,0,0,.6) 70%,rgba(0,0,0,0) 100%);padding:16px 14px 8px 14px;display:flex;align-items:center;gap:12px;backdrop-filter:saturate(1.1) blur(4px);}
    .brand{font-weight:800;font-size:22px;letter-spacing:.5px;color:var(--accent)}
    .search{display:flex;gap:8px;align-items:center;margin-left:auto;flex:1;max-width:680px}
    .search input{width:100%;padding:12px 14px;border-radius:999px;border:1px solid #2a2a2a;background:#0c0c0c;color:var(--text);outline:none}
    .search button{padding:12px 16px;border-radius:999px;border:none;background:var(--accent);color:white;font-weight:700}
    h2{margin:10px 14px}
    .row-wrap{position:relative}
    .row{display:flex;gap:12px;overflow-x:auto;scroll-behavior:smooth;padding:12px 14px}
    .row::-webkit-scrollbar{display:none}
    .nav-btn{position:absolute;top:50%;transform:translateY(-50%);border:none;background:rgba(0,0,0,.55);color:white;width:38px;height:64px;border-radius:10px;display:grid;place-items:center;box-shadow:0 10px 30px var(--shadow);}
    .nav-btn:hover{background:rgba(0,0,0,.75)}
    .nav-left{left:6px}
    .nav-right{right:6px}
    .card{min-width:150px;max-width:150px;border-radius:12px;overflow:hidden;background:var(--card);box-shadow:0 10px 25px var(--shadow);cursor:pointer;transition:transform .2s ease;text-align:center}
    .card:hover{transform:translateY(-4px) scale(1.03)}
    .poster{width:100%;aspect-ratio:2/3;object-fit:cover;display:block}
    .meta{padding:8px}
    .title{font-size:14px;font-weight:700;line-height:1.2}
    .sub{font-size:12px;color:var(--muted);margin-top:4px}
    .modal{position:fixed;inset:0;background:rgba(0,0,0,.7);display:none;align-items:center;justify-content:center;padding:16px}
    .modal.open{display:flex;overflow:auto}
    .sheet{width:min(900px,100%);background:#111;border:1px solid #222;border-radius:16px;overflow:hidden;box-shadow:0 30px 80px rgba(0,0,0,.6)}
    .sheet-head{display:flex;gap:16px;flex-wrap:wrap}
    .sheet-head img{width:200px;aspect-ratio:2/3;object-fit:cover}
    .sheet-body{padding:16px}
    .sheet-title{font-size:22px;font-weight:800;margin:0}
    .overview{color:#d6d6d6;line-height:1.6;margin-top:6px}
    .chips{display:flex;gap:10px;flex-wrap:wrap;margin-top:10px}
    .chip{background:#1f1f1f;border:1px solid #2a2a2a;border-radius:999px;padding:6px 10px;font-size:12px;color:#ddd}
    .actions{margin-top:14px;display:flex;gap:10px;flex-wrap:wrap}
    .btn{border:none;border-radius:10px;padding:12px 14px;font-weight:700;cursor:pointer}
    .btn.primary{background:var(--accent);color:white}
    .btn.ghost{background:#1a1a1a;color:#eee;border:1px solid #2a2a2a}
    @media (max-width:520px){.card{min-width:120px;max-width:120px}.sheet-head img{width:140px}}
    .note{color:#aaa;font-size:12px;margin:8px 14px}
  </style>
</head>
<body>
  <header>
    <div class="brand">MyFlix</div>
    <form id="searchForm" class="search" autocomplete="off">
      <input id="searchInput" type="search" placeholder="Search movies..." />
      <button type="submit">Search</button>
    </form>
  </header>  <p class="note">⚠️ Make sure to replace <code>API_KEY</code> below with your personal TMDB API key.</p>  <section>
    <h2>Trending Today</h2>
    <div class="row-wrap">
      <button class="nav-btn nav-left" data-target="trending">‹</button>
      <div class="row" id="trending"></div>
      <button class="nav-btn nav-right" data-target="trending">›</button>
    </div>
  </section>  <section>
    <h2>Top Rated</h2>
    <div class="row-wrap">
      <button class="nav-btn nav-left" data-target="topRated">‹</button>
      <div class="row" id="topRated"></div>
      <button class="nav-btn nav-right" data-target="topRated">›</button>
    </div>
  </section>  <section>
    <h2>Upcoming</h2>
    <div class="row-wrap">
      <button class="nav-btn nav-left" data-target="upcoming">‹</button>
      <div class="row" id="upcoming"></div>
      <button class="nav-btn nav-right" data-target="upcoming">›</button>
    </div>
  </section>  <section>
    <h2>Action</h2>
    <div class="row-wrap">
      <button class="nav-btn nav-left" data-target="action">‹</button>
      <div class="row" id="action"></div>
      <button class="nav-btn nav-right" data-target="action">›</button>
    </div>
  </section>  <section>
    <h2>Comedy</h2>
    <div class="row-wrap">
      <button class="nav-btn nav-left" data-target="comedy">‹</button>
      <div class="row" id="comedy"></div>
      <button class="nav-btn nav-right" data-target="comedy">›</button>
    </div>
  </section>  <section>
    <h2>Horror</h2>
    <div class="row-wrap">
      <button class="nav-btn nav-left" data-target="horror">‹</button>
      <div class="row" id="horror"></div>
      <button class="nav-btn nav-right" data-target="horror">›</button>
    </div>
  </section>  <section>
    <h2>Romance</h2>
    <div class="row-wrap">
      <button class="nav-btn nav-left" data-target="romance">‹</button>
      <div class="row" id="romance"></div>
      <button class="nav-btn nav-right" data-target="romance">›</button>
    </div>
  </section>  <section id="searchSection" style="display:none">
    <h2 id="searchTitle">Search Results</h2>
    <div class="row" id="searchResults"></div>
  </section>  <div class="modal" id="modal">
    <div class="sheet">
      <div class="close-x" id="closeModal">×</div>
      <div class="sheet-body">
        <div class="sheet-head">
          <img id="mPoster" alt="Poster" />
          <div>
            <h1 class="sheet-title" id="mTitle"></h1>
            <div class="chips" id="mChips"></div>
            <p class="overview" id="mOverview"></p>
            <div class="actions">
              <button class="btn primary" id="trailerBtn">Watch Trailer</button>
              <button class="btn ghost" id="imdbBtn">Open on TMDB</button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>  <script>
    // 🔑 REPLACE THIS WITH YOUR TMDB API KEY
    const API_KEY = "YOUR_TMDB_API_KEY_HERE";
    const BASE_URL = "https://api.themoviedb.org/3";
    const IMG = {w342:"https://image.tmdb.org/t/p/w342"};
    const NO_POSTER = "https://placehold.co/300x450?text=No+Poster";

    const qs = (sel, el=document)=>el.querySelector(sel);
    const qsa = (sel, el=document)=>[...el.querySelectorAll(sel)];

    function cardHTML(m){
      const title = m.title||m.name||"Untitled";
      const date = m.release_date||m.first_air_date||"";
      const year = date?new Date(date).getFullYear():"";
      const poster = m.poster_path?IMG.w342+m.poster_path:NO_POSTER;
      const rating = (m.vote_average||0).toFixed(1);
      return `<article class="card" data-id="${m.id}"><img class="poster" src="${poster}" alt="${title}" /><div class="meta"><div class="title">${title}</div><div class="sub">${year} • ⭐ ${rating}</div></div></article>`;
    }

    async function api(path, params={}){
      const url=new URL(BASE_URL+path);
      url.searchParams.set('api_key',API_KEY);
      for(const[k,v]of Object.entries(params)) url.searchParams.set(k,v);
      const res=await fetch(url);
      if(!res.ok) throw new Error('API error');
      return res.json();
    }

    async function fillRow(containerId, endpoint, params={}){
      try{
        const data = await api(endpoint, params);
        const list = data.results||[];
        qs('#'+containerId).innerHTML = list.map(cardHTML).join('');
      }catch(e){qs('#'+containerId).innerHTML='<div class="sub">Could not load.</div>'}
    }

    // Fill rows with movies
    fillRow('trending','/trending/movie/day');
    fillRow('topRated','/movie/top_rated');
    fillRow('upcoming','/movie/upcoming');
    fillRow('action','/discover/movie',{with_genres:28});
    fillRow('comedy','/discover/movie',{with_genres:35});
    fillRow('horror','/discover/movie',{with_genres:27});
    fillRow('romance','/discover/movie',{with_genres:10749});

    qsa('.nav-btn').forEach(btn=>{btn.addEventListener('click',()=>{
      const id = btn.getAttribute('data-target');
      const row = qs('#'+id);
      const amount = row.clientWidth*0.9;
      row.scrollBy({left:btn.classList.contains('nav-left')?-amount:amount,behavior:'smooth'});
    });});

    const searchForm = qs('#searchForm');
    const searchInput = qs('#searchInput');
    const searchSection = qs('#searchSection');
    const searchTitle = qs('#searchTitle');
    searchForm.addEventListener('submit',async e=>{
      e.preventDefault();
      const q = searchInput.value.trim();
      if(!q) return;
      searchTitle.textContent=`Search Results for "${q}"`;
      searchSection.style.display='block';
      const res = await api('/search/movie',{query:q});
      qs('#searchResults').innerHTML=(res.results||[]).map(cardHTML).join('');
      window.scrollTo({top:0,behavior:'smooth'});
    });

    const modal=qs('#modal');
    const closeModal=qs('#closeModal');
    const mTitle=qs('#mTitle');
    const mPoster=qs('#mPoster');
    const mChips=qs('#mChips');
    const mOverview=qs('#mOverview');
    const trailerBtn=qs('#trailerBtn');
    const imdbBtn=qs('#imdbBtn');

    function openModal(){modal.classList.add('open');document.body.style.overflow='hidden'}
    function hideModal(){modal.classList.remove('open');document.body.style.overflow='auto'}
    closeModal.addEventListener('click',hideModal);
    modal.addEventListener('click',e=>{if(e.target===modal)hideModal()});

    async function showDetails(id){
      try{
        const [details,videos,credits]=await Promise.all([api(`/movie/${id}`),api(`/movie/${id}/videos`),api(`/movie/${id}/credits`)]);
        const title=details.title||'Untitled';
        mTitle.textContent=title;
        mPoster.src=details.poster_path?IMG.w342+details.poster_path:NO_POSTER;
        mPoster.alt=title;
        mOverview.textContent=details.overview||'No overview available.';
        const chips=[];
        const year = details.release_date?new Date(details.release_date).getFullYear():'';
        if(year) chips.push(year);
        chips.push(`⭐ ${(details.vote_average||0).toFixed(1)} / 10`);
        if(details.runtime) chips.push(details.runtime+' min');
        if(details.genres?.length) chips.push(...details.genres.slice(0,3).map(g=>g.name));
        if(credits?.crew){const dir = credits.crew.find(c=>c.job==='Director');if(dir) chips.push('Dir: '+dir.name);}
        mChips.innerHTML = chips.map(c=>`<span class="chip">${c}</span>`).join('');
        const yt = (videos.results||[]).find(v=>v.site==='YouTube' && v.type.includes('Trailer'));
        trailerBtn.onclick=()=>{if(yt) window.open(`https://www.youtube.com/watch?v=${yt.key}`,'_blank'); else alert('Trailer not available.')};
        imdbBtn.onclick=()=> window.open(`https://www.themoviedb.org/movie/${id}`,'_blank');
        openModal();
      }catch(e){alert('Could not load details.')}
    }

    document.body.addEventListener('click',e=>{const card=e.target.closest('.card');if(card&&card.dataset.id){showDetails(card.dataset.id)}});
  </script></body>
</html>
