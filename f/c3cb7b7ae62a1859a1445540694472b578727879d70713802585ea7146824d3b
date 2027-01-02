'use strict';
// Advertising in the world of the game, without graphics: what may be shown, where, how often, and how its visibility is counted.
// Read Docs/ADVERTISING.md first. In short: paid advertising is switched off by AdvertisementPolicy until people have
// finished and signed the policy and legal review; without it only the game's own boards and invented samples appear.
(function (g) {
  const DAY = 86400000, isText = (s, n) => typeof s === 'string' && s.trim().length > 0 && s.length <= n, hex64 = /^[0-9a-f]{64}$/;
  /** The only kinds of content that may stand on a board. Everything that is not named here is refused. */
  const ALLOWED = ['game', 'road-safety', 'health-safety', 'education', 'books', 'libraries', 'museums', 'nature', 'sports', 'toys', 'family-events', 'family-travel', 'bicycles', 'vehicle-care'];
  /** Words that send a creative back to a person even if its category is allowed (Azerbaijani, Russian, English). */
  const BLOCKED = /(?<!\p{L})(alkoqol|alcohol|алкогол|pivə|beer|пиво|araq(?!\p{L}*əş)|vodka|водк|şərab|wine|вино|tütün|siqaret|tobacco|cigar|сигарет|vape|вейп|qəlyan|kazino|casino|казино|qumar|gambl|азартн|mərc|bet(s|ting)?(?!\p{L})|ставк|lotere|lottery|лотере|tanışlıq|dating|знакомств|seks|sex|секс|silah|weapon|оруж|kredit|loan|кредит|kripto|crypto|крипто|yalnız bu gün|indi al|tez al|buy now|купи сейчас|valideyninə de|ask your parents|попроси родител|pulsuz hədiyyə|free gift|www\.|https?:|qr(?!\p{L}))|\.(com|az|ru|net)(?!\p{L})/iu;
  const blocked = s => BLOCKED.test(s) || BLOCKED.test(s.toLocaleLowerCase('az').replace(/i\u0307/g, 'i')); // İ and I are two letters here
  const SPACE = 170; // metres between any two boards
  const TYPES = ['road', 'premium', 'city', 'gas', 'race', 'led', 'bridge', 'tunnel', 'result'], KINDS = ['house', 'sample', 'paid'], TERRAIN = ['city', 'village', 'country', 'mountain', 'coast', 'circuit'];
  const STATES = ['draft', 'submitted', 'approved', 'rejected', 'withdrawn'];

  /** One picture for a board: painted by the game (draw) or a finished image file named by its hash. */
  class AdvertisementAsset {
    constructor(d) { Object.assign(this, { id: '', name: '', line: '', alt: '', back: '#ffffff', ink: '#10263b', spot: '#10263b', draw: null, image: null, width: 0, height: 0, bytes: 0, animated: false, audio: false, link: null }, d); }
    problems() {
      const p = []; if (!/^[a-z0-9-]{2,40}$/.test(this.id)) p.push('id'); if (!isText(this.alt, 160)) p.push('alt text is missing'); if (this.animated) p.push('moving pictures are not allowed'); if (this.audio) p.push('sound is not allowed'); if (this.link) p.push('links are not allowed: boards cannot be clicked');
      if (this.image) { if (!hex64.test(this.image)) p.push('image must be named by its sha-256'); if (this.width !== 1024 || this.height !== 512) p.push('image must be 1024 x 512'); if (!(this.bytes > 0 && this.bytes <= 400000)) p.push('image must be at most 400 kB'); } else if (!isText(this.name, 24) || !isText(this.draw, 12)) p.push('neither an image nor a painted board');
      for (const c of [this.back, this.ink, this.spot]) if (!/^#[0-9a-f]{6}$/i.test(c)) p.push('colour ' + c); if (blocked([this.name, this.line, this.alt].join(' '))) p.push('blocked words'); return p;
    }
  }
  /** Who shows what, where, when and how often, and whether somebody has approved it. */
  class AdvertisementCampaign {
    constructor(d) { Object.assign(this, { id: '', kind: 'sample', sponsor: '', category: '', assets: [], placements: ['road', 'city'], terrain: ['*'], countries: ['*'], start: null, end: null, weight: 1, perSession: 6, minMetres: 250, approval: { state: 'draft' } }, d); this.assets = this.assets.map(a => new AdvertisementAsset(a)); }
    get paid() { return this.kind === 'paid'; }
    /** Everything that a reviewer has seen, as one text: if a word of it changes, the approval is void. */
    content() { const { approval, ...rest } = this; const sort = v => Array.isArray(v) ? v.map(sort) : v && typeof v === 'object' ? Object.fromEntries(Object.keys(v).sort().map(k => [k, sort(v[k])])) : v; return JSON.stringify(sort(JSON.parse(JSON.stringify(rest)))); }
    problems() {
      const p = []; if (!/^[a-z0-9-]{2,40}$/.test(this.id)) p.push('id'); if (!KINDS.includes(this.kind)) p.push('kind'); if (!ALLOWED.includes(this.category)) p.push('category is not on the list for children: ' + this.category); if (!this.assets.length || this.assets.length > 8) p.push('1 to 8 pictures are needed'); if (new Set(this.assets.map(a => a.id)).size !== this.assets.length) p.push('two pictures have the same id');
      if (!this.placements.length || this.placements.some(t => !TYPES.includes(t))) p.push('placement'); if (!this.terrain.length || this.terrain.some(t => t !== '*' && !TERRAIN.includes(t))) p.push('terrain'); if (!this.countries.length || this.countries.some(c => c !== '*' && !/^[A-Z]{2}$/.test(c))) p.push('country');
      const a = Date.parse(this.start), b = Date.parse(this.end); if (this.start !== null && isNaN(a) || this.end !== null && isNaN(b)) p.push('dates'); if (this.paid) { if (!isText(this.sponsor, 60)) p.push('a paid campaign must name its sponsor'); if (isNaN(a) || isNaN(b) || !(b > a) || b - a > 370 * DAY) p.push('a paid campaign needs a start and an end, at most a year apart'); if (this.countries.includes('*')) p.push('a paid campaign must name its countries: laws differ'); }
      if (!(this.weight > 0 && this.weight <= 5)) p.push('weight'); if (!(this.perSession >= 1 && this.perSession <= 6)) p.push('at most 6 boards in a session'); if (!(this.minMetres >= 250)) p.push('at least 250 m between two boards of one campaign'); if (blocked(this.sponsor)) p.push('blocked words in the sponsor'); for (const q of this.assets) for (const e of q.problems()) p.push(q.id + ': ' + e); return p;
    }
    running(now) { return (this.start === null || now >= Date.parse(this.start)) && (this.end === null || now < Date.parse(this.end)); }
  }
  /** A place for a board. street: boards in one street never repeat a picture. */
  class AdvertisementPlacement { constructor(d) { Object.assign(this, { id: '', type: 'road', street: '', terrain: 'country', country: '*', x: 0, y: 0, z: 0, yaw: 0, size: 1, asset: null, campaign: null }, d); } }

  /** The gate. Paid boards need every one of these reviews, done by a named person and not out of date, and the switch itself. */
  const REVIEWS = ['google-play-families', 'children-advertising-law', 'privacy-assessment', 'creative-standards'];
  class AdvertisementPolicy {
    constructor(d) { Object.assign(this, { version: 1, paidEnabled: false, slowViewForPaid: false, reviews: {} }, d); }
    missing(now) { return REVIEWS.filter(k => { const r = this.reviews[k]; return !(r && r.result === 'passed' && isText(r.by, 80) && isText(r.reference, 300) && Date.parse(r.date) <= now && now - Date.parse(r.date) < 370 * DAY); }); }
    open(now) { return this.paidEnabled === true && this.missing(now).length === 0; }
  }
  /** What parents choose. Boards of sponsors are off until a parent switches them on, whatever the gate says. */
  const PARENT = { boards: true, sponsors: false, slow: 'on', counting: true, share: false };
  const LED = { pictures: 3, hold: 14, fade: 2 }; // a screen shows up to three pictures, each long enough to be a board and not a film, with a slow change
  const all = p => p.list || [p]; // what a place shows: one picture, or the pictures of a screen

  class BillboardManager {
    constructor(o = {}) { this.policy = new AdvertisementPolicy(o.policy); this.parent = { ...PARENT, ...o.parent }; this.digest = o.digest || null; this.campaigns = []; this.refused = []; this.shown = new Map(); this.random = o.random || Math.random; }
    /** list: plain data. Whatever is not in order is left out and named in refused. digest(text) → sha-256 of a text. */
    load(list, now) {
      this.campaigns = []; this.refused = []; for (const d of list || []) { let c, p; try { c = new AdvertisementCampaign(d); p = c.problems(); } catch (e) { this.refused.push([d && d.id, ['unreadable']]); continue; } const a = c.approval || {};
        if (a.state !== 'approved') p.push('not approved'); else { if (!isText(a.by, 80)) p.push('approved by nobody'); if (this.digest && a.content !== this.digest(c.content())) p.push('changed after the approval'); if (c.paid && (!isText(a.author, 80) || a.author === a.by)) p.push('author and reviewer must be two people'); }
        if (p.length) this.refused.push([c.id, p]); else this.campaigns.push(c); } return this.campaigns.length;
    }
    allowed(c, now) { return this.parent.boards && c.running(now) && (!c.paid || this.policy.open(now) && this.parent.sponsors); }
    fits(c, p) { return c.placements.includes(p.type) && (c.terrain.includes('*') || c.terrain.includes(p.terrain)) && (c.countries.includes('*') || c.countries.includes(p.country === '*' ? 'XX' : p.country)); } // XX: the invented world and the circuits, which lie in no country; a campaign has to name it
    /**
     * Gives every place a picture. In one street no picture comes twice, two boards of a campaign stand far apart, a campaign has a
     * limit for the session. A place for which nothing is left stays empty: rather no board than the same one again.
     * keep: places that already have a picture and stay (the map grew). around: other boards that stand there and count for all this.
     */
    assign(places, now, keep = [], around = []) {
      const streets = new Map(), out = [], used = new Map(); const note = p => { for (const q of all(p)) mark(p, q); out.push(p); }, mark = (p, q) => { (streets.get(p.street) || streets.set(p.street, new Set()).get(p.street)).add(q.asset.id); used.set(q.campaign.id, (used.get(q.campaign.id) || 0) + 1); }; for (const p of around) note(p); const old = new Map(keep.map(p => [p.id, p])), rest = [];
      for (const d of places) { const p = new AdvertisementPlacement(d), k = old.get(p.id); if (k && k.asset && this.allowed(k.campaign, now)) { p.asset = k.asset; p.campaign = k.campaign; if (k.list) p.list = k.list.filter(q => this.allowed(q.campaign, now)); note(p); } else rest.push(p); }
      // a long street with more places than pictures: the boards that stay are spread over the whole of it
      const by = new Map(); for (const p of rest) (by.get(p.street) || by.set(p.street, []).get(p.street)).push(p); const go = []; for (const [street, l] of by) { const n = new Set(l.flatMap(p => this.campaigns.filter(c => this.allowed(c, now) && this.fits(c, p)).flatMap(c => c.assets.map(a => a.id)))).size - (streets.get(street) || new Set()).size; if (n <= 0) continue; if (l.length <= n) go.push(...l); else for (let i = 0; i < n; i++) go.push(l[Math.floor((i + .5) * l.length / n)]); }
      for (const p of go) { if (out.some(o => Math.hypot(o.x - p.x, o.z - p.z) < SPACE)) continue; const best = this.best(p, now, out, streets.get(p.street), used); if (best) { [p.campaign, p.asset] = best; note(p); } }
      // the screens get their other pictures last, from what is left, so that they take nothing away from the boards
      for (const p of out.slice(around.length)) if (p.type === 'led' && !p.list) { p.list = [{ campaign: p.campaign, asset: p.asset }]; while (p.list.length < LED.pictures) { const b = this.best(p, now, out.filter(o => o !== p), streets.get(p.street), used); if (!b) break; const q = { campaign: b[0], asset: b[1] }; p.list.push(q); mark(p, q); } }
      return out.slice(around.length);
    }
    /** The picture that suits place p best, [campaign, asset], or null. out: boards that stand; S: pictures of this street. */
    best(p, now, out, S, used) {
      let best = null, high = -1e9; for (const c of this.campaigns) { if (!this.allowed(c, now) || !this.fits(c, p) || c.kind !== 'house' && (used.get(c.id) || 0) >= c.perSession) continue;
          let near = 1e9; for (const o of out) if (all(o).some(q => q.campaign === c)) near = Math.min(near, Math.hypot(o.x - p.x, o.z - p.z)); if (near < c.minMetres) continue; for (const a of c.assets) { if (S && S.has(a.id)) continue; let same = 1e9, count = 0; for (const o of out) if (all(o).some(q => q.asset.id === a.id)) { same = Math.min(same, Math.hypot(o.x - p.x, o.z - p.z)); count++; } if (same < c.minMetres) continue; const v = c.weight * (.6 + .8 * this.random()) - count * 1.4 + Math.min(1, same / 3000) + (c.terrain.includes('*') ? 0 : .8) + this.due(c); if (v > high) { high = v; best = [c, a]; } } }
      return best;
    }
    /** How long a campaign has waited for its turn on this device, -1.5..1.5: whoever was driven past less often comes first. turns: campaign → passes, kept on the device only. */
    due(c) { const t = this.turns || {}, l = this.campaigns, own = (t[c.id] || 0) / c.weight, mean = l.reduce((s, q) => s + (t[q.id] || 0) / q.weight, 0) / (l.length || 1); return Math.max(-1.5, Math.min(1.5, (mean - own) * .5)); }
    /** The player has driven past p: counts it and looks for the picture whose turn it is now, {campaign, asset}, or null = the old one stays. The rules of assign hold: street, distance, number of boards. */
    next(p, now, out) {
      const t = this.turns || (this.turns = {}); t[p.campaign.id] = (t[p.campaign.id] || 0) + 1; const rest = out.filter(o => o !== p && o.asset), S = new Set([p.asset.id]), used = new Map();
      for (const o of rest) for (const q of all(o)) { if (o.street === p.street) S.add(q.asset.id); used.set(q.campaign.id, (used.get(q.campaign.id) || 0) + 1); } for (const q of p.list || []) S.add(q.asset.id);
      let best = null, low = 1e9; for (const c of this.campaigns) { if (!this.allowed(c, now) || !this.fits(c, p) || c.kind !== 'house' && (used.get(c.id) || 0) >= c.perSession || rest.some(o => all(o).some(q => q.campaign === c) && Math.hypot(o.x - p.x, o.z - p.z) < c.minMetres)) continue;
        for (const a of c.assets) { if (S.has(a.id)) continue; const v = (t[c.id] || 0) / c.weight + (c === p.campaign ? .6 : 0) + this.random() * .5 - (c.terrain.includes('*') ? 0 : .2); if (v < low) { low = v; best = { campaign: c, asset: a }; } } }
      return best;
    }
    /** One picture for a place that is not in the world, such as the page with the result. last: not this one again. */
    one(d, now, last = '') { const p = new AdvertisementPlacement(d), l = this.campaigns.filter(c => this.allowed(c, now) && this.fits(c, p)).flatMap(c => c.assets.map(asset => ({ campaign: c, asset }))), n = l.filter(q => q.asset.id !== last), s = n.length ? n : l; return s.length ? Object.assign(p, s[Math.floor(this.random() * s.length)]) : null; }
  }

  /**
   * The list that came with the game and the one that the owner has published himself, as one. The owner's may hide campaigns of the
   * first, add own ones (their ids begin with o-) and carries the policy. Sponsors first, samples last: there is room for so many pictures.
   */
  function merge(base, own) {
    const order = c => ['paid', 'house', 'sample'].indexOf(c.kind), off = own && Array.isArray(own.off) ? own.off : [], l = [...(base.campaigns || []).filter(c => !off.includes(c.id)), ...(own && Array.isArray(own.campaigns) ? own.campaigns.filter(c => c && /^o-/.test(c.id) && ['paid', 'house'].includes(c.kind)) : [])];
    return { ...base, policy: own && own.policy || base.policy, campaigns: l.sort((a, b) => order(a) - order(b)) };
  }

  // ---------- visibility: counted on the device, in sums only ----------
  /** Share of a board that is inside the picture and its size on the screen. corners: four [x, y, z]; m: 16 numbers, projection x view. */
  function project(corners, m, width, height) {
    let poly = corners.map(([x, y, z]) => [0, 1, 2, 3].map(i => m[i] * x + m[4 + i] * y + m[8 + i] * z + m[12 + i])); if (poly.every(p => p[3] <= .05)) return { inside: 0, pixels: 0, share: 0 }; const size = l => { let s = 0; for (let i = 0; i < l.length; i++) { const a = l[i], b = l[(i + 1) % l.length]; s += a[0] * b[1] - b[0] * a[1]; } return Math.abs(s) / 2; }, flat = l => l.map(p => [p[0] / p[3], p[1] / p[3]]);
    const cut = (l, f) => { const o = []; for (let i = 0; i < l.length; i++) { const a = l[i], b = l[(i + 1) % l.length], u = f(a), v = f(b); if (u >= 0) o.push(a); if (u >= 0 !== v >= 0) { const t = u / (u - v); o.push(a.map((q, k) => q + (b[k] - q) * t)); } } return o; };
    poly = cut(poly, p => p[3] - .05); if (poly.length < 3) return { inside: 0, pixels: 0, share: 0 }; const whole = size(flat(poly)); for (const f of [p => p[3] - p[0], p => p[3] + p[0], p => p[3] - p[1], p => p[3] + p[1]]) { poly = cut(poly, f); if (poly.length < 3) return { inside: 0, pixels: 0, share: 0 }; }
    const seen = size(flat(poly)); return { inside: whole > 1e-9 ? Math.min(1, seen / whole) : 0, pixels: seen / 4 * width * height, share: seen / 4 };
  }
  const VIEW = { distance: 160, facing: .3, inside: .5, open: .5, pixels: 1500, seconds: 1 };
  /**
   * "Technically visible" and nothing more: that a board was in the picture does not say that anybody looked at it.
   * No names, no ids, no places, no times of the day, no history of a player: only sums for a campaign and a kind of place.
   */
  class AdvertisementAnalytics {
    constructor(saved, sent) { this.sums = {}; this.sent = {}; for (const k in sent || {}) if (/^[a-z0-9-]+\|[a-z]+$/.test(k)) this.sent[k] = this.row(sent[k]); for (const k in saved || {}) if (/^[a-z0-9-]+\|[a-z]+$/.test(k)) this.sums[k] = this.row(saved[k]); this.now = new Map(); this.sessions = new Set(); this.on = true; }
    row(r = {}) { const o = {}; for (const k of ['placed', 'inView', 'viewable', 'whole', 'seconds', 'sessions']) o[k] = Number.isFinite(r[k]) && r[k] >= 0 ? r[k] : 0; return o; }
    at(p) { const k = p.campaign.id + '|' + p.type; return this.sums[k] || (this.sums[k] = this.row()); }
    session() { this.sessions.clear(); this.now.clear(); }
    placed(list) { if (this.on) for (const p of list) for (const q of all(p)) this.at({ campaign: q.campaign, type: p.type }).placed++; }
    /** seen: {distance, facing 0..1, inside 0..1, open 0..1 (not hidden by houses or cars), pixels}; dt: seconds since the last call. */
    observe(p, seen, dt) {
      if (!this.on) return false; const s = this.now.get(p.id) || { t: 0, in: false, done: false, whole: false }, ok = seen.distance <= VIEW.distance && seen.facing >= VIEW.facing && seen.inside >= VIEW.inside && seen.open >= VIEW.open && seen.pixels >= VIEW.pixels, r = this.at(p);
      if (seen.inside > 0 && seen.facing > 0 && seen.distance <= VIEW.distance && !s.in) { s.in = true; r.inView++; } if (ok) { s.t += dt; r.seconds += dt; if (seen.inside > .99 && seen.open > .99 && !s.whole) { s.whole = true; r.whole++; } if (s.t >= VIEW.seconds && !s.done) { s.done = true; r.viewable++; if (!this.sessions.has(p.campaign.id)) { this.sessions.add(p.campaign.id); r.sessions++; } } } else s.t = 0;
      if (seen.inside <= 0 && s.in) this.now.delete(p.id); else this.now.set(p.id, s); return ok;
    }
    /** For people outside the family: rounded to tens, and nothing at all below twenty. */
    report() { const out = []; for (const k in this.sums) { const r = this.sums[k], [campaign, place] = k.split('|'); if (r.viewable < 20) { out.push({ campaign, place, note: 'fewer than 20' }); continue; } const t = v => Math.round(v / 10) * 10; out.push({ campaign, place, placed: t(r.placed), inView: t(r.inView), viewable: t(r.viewable), whole: t(r.whole), meanSeconds: Math.round(r.seconds / Math.max(1, r.viewable) * 2) / 2, sessions: t(r.sessions) }); } return out; }
    /**
     * What a parent allows to be sent: how much the sums have grown since the last time, for the named campaigns only. Nothing else
     * goes along: no name or number of the device, no time, no place. Whole numbers.
     */
    parcel(ids) { const rows = []; for (const k in this.sums) { const [campaign, place] = k.split('|'); if (!ids.includes(campaign)) continue; const a = this.sums[k], b = this.sent[k] || this.row(), r = { campaign, place }; let n = 0; for (const q in a) { r[q] = Math.max(0, Math.round(a[q] - b[q])); n += r[q]; } if (n) rows.push(r); } this.packed = JSON.parse(JSON.stringify(this.sums)); return rows; }
    /** The last parcel has arrived. */
    delivered() { if (this.packed) this.sent = this.packed; this.packed = null; }
    clear() { this.sums = {}; this.sent = {}; this.packed = null; this.session(); }
  }

  /** The way of a campaign from an idea to a board. Used by Tools/ads.js; the game itself only reads the result. */
  class AdvertisementAdmin {
    constructor(data = {}, digest) { this.data = { serial: 0, policy: {}, report: null, campaigns: [], log: [], ...data }; this.digest = digest; }
    find(id) { const c = this.data.campaigns.find(q => q.id === id); if (!c) throw new Error('no campaign ' + id); return c; }
    write(who, what, id, note = '') { if (!isText(who, 80)) throw new Error('a name is needed'); this.data.log.push({ at: new Date().toISOString(), who, what, id, note }); }
    add(d, who) { if (this.data.campaigns.some(q => q.id === d.id)) throw new Error('the id exists already'); const c = { ...d, approval: { state: 'draft', author: who } }; this.data.campaigns.push(c); this.write(who, 'add', d.id); return c; }
    submit(id, who) { const c = this.find(id), p = new AdvertisementCampaign(c).problems(); if (p.length) throw new Error(p.join('; ')); if (!['draft', 'rejected'].includes(c.approval.state)) throw new Error('is ' + c.approval.state); c.approval = { state: 'submitted', author: c.approval.author || who }; this.write(who, 'submit', id); }
    /** checks: the reviewer must have looked at each of these, by name. */
    review(id, who, pass, checks = [], note = '') {
      const c = this.find(id); if (c.approval.state !== 'submitted') throw new Error('is ' + c.approval.state); if (c.kind === 'paid' && c.approval.author === who) throw new Error('the author cannot approve a paid campaign'); const p = new AdvertisementCampaign(c).problems(), open = AdvertisementAdmin.CHECKS.filter(k => !checks.includes(k)); if (pass && (p.length || open.length)) throw new Error([...p, ...open.map(k => 'not checked: ' + k)].join('; '));
      c.approval = pass ? { state: 'approved', author: c.approval.author, by: who, at: new Date().toISOString().slice(0, 10), checks, content: this.digest(new AdvertisementCampaign(c).content()) } : { state: 'rejected', author: c.approval.author, by: who, note }; this.write(who, pass ? 'approve' : 'reject', id, note);
    }
    withdraw(id, who, note) { this.find(id).approval = { state: 'withdrawn', by: who, note }; this.write(who, 'withdraw', id, note); }
    /** The file for the game: only approved campaigns, no log, no names of reviewers beyond what the game checks. */
    release() { this.data.serial++; return { serial: this.data.serial, policy: this.data.policy, report: this.data.report, owner: this.data.owner || null, campaigns: this.data.campaigns.filter(c => c.approval.state === 'approved') }; }
  }
  AdvertisementAdmin.CHECKS = ['suitable-for-children', 'claims-are-true', 'rights-to-pictures', 'marked-as-advertising', 'law-of-the-country'];

  /**
   * The slow picture at a board: where the camera stands so that the car and the board are both in it. car, board: [x, y, z] with z
   * running south as on the screen; fx, fz: the way of the car there. Low beside the car, on the far side from the board.
   */
  function frame(car, fx, fz, board, aspect, near = 1, roof = 1.4, long = 2.3) {
    // a bus, a truck or a van would hide the board: then the eye stands behind it and looks over its roof
    const tall = roof > 1.6, D = Math.hypot(board[0] - car[0], board[2] - car[2]) || 1, back = tall ? long + 5.5 : 6.2, aside = tall ? 1.6 : 2.7, t = (back + long) / (back + D), high = tall ? Math.max(roof + 1, (roof + .55 - (board[1] - car[1]) * t) / Math.max(.2, 1 - t)) : 1.5, top = tall ? roof * .75 : .7;
    const rx = -fz, rz = fx, side = (board[0] - car[0]) * rx + (board[2] - car[2]) * rz >= 0 ? 1 : -1, eye = [car[0] - fx * back - rx * side * aside * near, car[1] + Math.min(high, 9), car[2] - fz * back - rz * side * aside * near], to = p => { const v = p.map((q, i) => q - eye[i]), l = Math.hypot(...v); return v.map(q => q / l); };
    const a = to([car[0], car[1] + top, car[2]]), b = to(board), look = a.map((q, i) => q + b[i]), l = Math.hypot(...look) || 1; for (let i = 0; i < 3; i++) look[i] /= l; const half = Math.acos(Math.max(-1, Math.min(1, a[0] * look[0] + a[1] * look[1] + a[2] * look[2]))), size = 5.2 / Math.max(6, Math.hypot(...board.map((q, i) => q - eye[i]))) + .12;
    const wide = half + size, fov = 2 * Math.atan(Math.tan(Math.min(1.15, wide)) / Math.max(1, aspect)) * 180 / Math.PI; return { eye, at: eye.map((q, i) => q + look[i] * 20), fov: Math.max(40, Math.min(74, fov)), side };
  }
  /**
   * Is this the moment for the slow picture at board p? The same rule for every kind of board: on a post (both faces), on a wall,
   * on a bridge, above a tunnel. x, z: the car, yaw: its way. 0: no; otherwise how far ahead the board is.
   */
  function near(x, z, yaw, p) {
    const s = Math.sin(yaw), c = Math.cos(yaw), dx = p.x - x, dz = p.z - z, along = dx * s + dz * c, side = Math.abs(dx * c - dz * s), d = Math.hypot(dx, dz) || 1; if (along < (along_(p, yaw) ? 15 : 24) || along > 58 || side > 30) return 0;
    const f = (dx * Math.sin(p.yaw) + dz * Math.cos(p.yaw)) / d; return (along_(p, yaw) ? f > .12 : (p.wall ? f : Math.abs(f)) > .34) ? along : 0;
  }
  /** A board on a house that stands along the street: it opens up only when the car is close. */
  const along_ = (p, yaw) => p.wall && Math.abs(Math.cos(p.yaw - yaw)) < .5;
  /** How far ahead the board is when the slow picture ends; y: the height of the car. */
  const until = (p, yaw, y) => along_(p, yaw) ? 5 : Math.max(9, (p.cy - y) * 1.1);
  /** Every third board, the middle one of three, is left out. */
  const thin = list => list.filter((_, i) => i % 3 !== 1);
  g.Billboards = { SPACE, ALLOWED, TYPES, TERRAIN, STATES, REVIEWS, PARENT, VIEW, LED, AdvertisementAsset, AdvertisementCampaign, AdvertisementPlacement, AdvertisementPolicy, BillboardManager, AdvertisementAnalytics, AdvertisementAdmin, merge, project, frame, near, until, along: along_, thin };
})(typeof window === 'undefined' ? globalThis : window);
