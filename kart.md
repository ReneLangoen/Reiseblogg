---
layout: default
title: Reisekart
permalink: /kart/
---

<section class="page-intro">
  <h1>Reisekart</h1>
  <p class="page-subtitle">Et visuelt kart over hvor vi har vært, og hvordan vi har reist mellom stedene. Tallene på kartet indikerer ukenummeret vi var det aktuelle stedet. </p>
</section>

<div class="map-wrapper">
  <div class="map-legend">
    <div class="map-legend-title">Hvordan vi reiste</div>
    <div class="map-legend-items">
      <div class="map-legend-item" data-mode="Fly"><span class="map-legend-line" style="background:#1f78b4"></span>Fly</div>
      <div class="map-legend-item" data-mode="Bil"><span class="map-legend-line" style="background:#33a02c"></span>Bil</div>
      <div class="map-legend-item" data-mode="Buss"><span class="map-legend-line" style="background:#ff7f00"></span>Buss</div>
      <div class="map-legend-item" data-mode="Scooter"><span class="map-legend-line" style="background:#b15928"></span>Scooter</div>
      <div class="map-legend-item" data-mode="Båt"><span class="map-legend-line" style="background:#6a3d9a"></span>Båt</div>
      <div class="map-legend-item" data-mode="Tog"><span class="map-legend-line" style="background:#e31a1c"></span>Tog</div>
    </div>
  </div>
  <div id="travel-map" class="travel-map"></div>
</div>

<script>
  window.mapData = {
    locations: {{ site.data.map.locations | jsonify }},
    routes: {{ site.data.map.routes | jsonify }},
    routePaths: {{ site.data.route_paths | jsonify }},
    weeklyWalkingDistances: {{ site.posts | map: "walking_distance_km" | jsonify }}
  };
</script>

<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
<link href="https://unpkg.com/maplibre-gl@5/dist/maplibre-gl.css" rel="stylesheet" />
<script src="https://unpkg.com/maplibre-gl@5/dist/maplibre-gl.js"></script>
<script src="https://unpkg.com/@maplibre/maplibre-gl-leaflet@0.1.3/leaflet-maplibre-gl.js"></script>

<script>
  document.addEventListener("DOMContentLoaded", function () {
    const map = L.map('travel-map', {
      minZoom: 2,
      scrollWheelZoom: false
    }).setView([22, 120], 4);

    map.createPane('routePane');
    map.getPane('routePane').style.zIndex = 450;
    map.createPane('weekNodePane');
    map.getPane('weekNodePane').style.zIndex = 620;

    const modeColors = {
      Fly: '#1f78b4',
      Tog: '#e31a1c',
      Bil: '#33a02c',
      Buss: '#ff7f00',
      Scooter: '#b15928',
      Båt: '#6a3d9a'
    };
    const isRoadMode = mode => /bil|car|bus|scooter/i.test(String(mode || ''));

    const openFreeMapLayer = L.maplibreGL({
      style: 'https://tiles.openfreemap.org/styles/liberty'
    }).addTo(map);

    openFreeMapLayer.getMaplibreMap().on('load', () => {
      const glMap = openFreeMapLayer.getMaplibreMap();
      glMap.getStyle().layers.forEach((layer) => {
        if (layer.type === 'symbol' && layer.layout && layer.layout['text-field']) {
          glMap.setLayoutProperty(layer.id, 'text-field', [
            'coalesce',
            ['get', 'name:no'],
            ['get', 'name:nb'],
            ['get', 'name:en'],
            ['get', 'name:latin'],
            ['get', 'name']
          ]);
        }
      });
    });

    // Build a map of preferred location objects by id, preferring any non-ghost
    // occurrence when a location appears multiple times. Preserve the original
    // ordering based on first appearance in `mapData.locations`.
    const allLocations = mapData.locations || [];
    const preferredById = {};
    for (const loc of allLocations) {
      if (!loc || !loc.id) continue;
      if (!preferredById[loc.id]) {
        preferredById[loc.id] = loc;
      } else if (preferredById[loc.id].ghost && !loc.ghost) {
        // replace a previously-seen ghost with a later non-ghost
        preferredById[loc.id] = loc;
      }
    }
    const locationById = preferredById;

    // visibleLocations: iterate original list order, include each id once and
    // use the preferred (non-ghost when available) instance for visibility.
    const seenIds = new Set();
    const visibleLocations = [];
    for (const loc of allLocations) {
      if (!loc || !loc.id) continue;
      if (seenIds.has(loc.id)) continue;
      seenIds.add(loc.id);
      const preferred = preferredById[loc.id] || loc;
      if (!preferred.ghost) visibleLocations.push(preferred);
    }

    // Norwegian number formatter used for tooltips and stats
    const nbFmt = new Intl.NumberFormat('nb-NO', { maximumFractionDigits: 0 });
    const nf = v => (typeof v === 'number' && isFinite(v)) ? nbFmt.format(Math.round(v)) : v;
    const markerColor = '#4f7d76';

    const mapContainer = map.getContainer();
    mapContainer.addEventListener('mouseenter', () => map.scrollWheelZoom.enable());
    mapContainer.addEventListener('mouseleave', () => map.scrollWheelZoom.disable());
    L.DomEvent.disableScrollPropagation(mapContainer);
    mapContainer.addEventListener('wheel', event => {
      if (map.scrollWheelZoom.enabled()) {
        event.preventDefault();
      }
    }, { passive: false });

    // Great-circle interpolation for geodesic routes
    function interpolateGreatCircle(lat1, lon1, lat2, lon2, segments) {
      const toRad = v => v * Math.PI / 180;
      const toDeg = v => v * 180 / Math.PI;
      const φ1 = toRad(lat1), λ1 = toRad(lon1);
      const φ2 = toRad(lat2), λ2 = toRad(lon2);
      const Δφ = φ2 - φ1;
      const Δλ = λ2 - λ1;
      const a = Math.sin(Δφ/2)*Math.sin(Δφ/2) + Math.cos(φ1)*Math.cos(φ2)*Math.sin(Δλ/2)*Math.sin(Δλ/2);
      const δ = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1-a)); // angular distance in radians
      if (δ === 0) return [[lat1, lon1]];
      const R = 6371; // km
      // choose segments based on distance (approx 50 km per segment)
      const approxKm = δ * R;
      const segs = segments || Math.min(128, Math.max(2, Math.ceil(approxKm / 50)));
      const points = [];
      for (let i = 0; i <= segs; i++) {
        const f = i / segs;
        const A = Math.sin((1 - f) * δ) / Math.sin(δ);
        const B = Math.sin(f * δ) / Math.sin(δ);
        const x = A * Math.cos(φ1) * Math.cos(λ1) + B * Math.cos(φ2) * Math.cos(λ2);
        const y = A * Math.cos(φ1) * Math.sin(λ1) + B * Math.cos(φ2) * Math.sin(λ2);
        const z = A * Math.sin(φ1) + B * Math.sin(φ2);
        const φ = Math.atan2(z, Math.sqrt(x * x + y * y));
        const λ = Math.atan2(y, x);
        points.push([toDeg(φ), toDeg(λ)]);
      }
      return points;
    }

    // helper: haversine distance (km)
    function haversine(lat1, lon1, lat2, lon2) {
      const R = 6371; // km
      const toRad = v => v * Math.PI / 180;
      const dLat = toRad(lat2 - lat1);
      const dLon = toRad(lon2 - lon1);
      const a = Math.sin(dLat/2) * Math.sin(dLat/2) + Math.cos(toRad(lat1)) * Math.cos(toRad(lat2)) * Math.sin(dLon/2) * Math.sin(dLon/2);
      const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1-a));
      return R * c;
    }

    // Render routes from stored geometry or locally calculated great-circle paths.
    function renderRoute(route) {
      const from = locationById[route.from];
      const to = locationById[route.to];
      if (!from || !to) return;
      // render routes even when endpoints are ghost; ghost locations are hidden
      // as markers but should still be part of route sequences

      let linePoints = null;
      let routeDist = 0;

      // Special case: Bergen -> Bangkok should be drawn as two geodesic legs via Munich
      if (route.from === 'bergen' && route.to === 'bangkok') {
        const munich = { lat: 48.1351, lng: 11.5820 };
        const part1 = interpolateGreatCircle(from.lat, from.lng, munich.lat, munich.lng);
        const part2 = interpolateGreatCircle(munich.lat, munich.lng, to.lat, to.lng);
        linePoints = part1.concat(part2.slice(1));
      }

      // Road paths are directional; legacy train paths can be reversed.
      if (!linePoints && !(route.points && route.points.length)) {
        const paths = window.mapData.routePaths || {};
        const road = isRoadMode(route.mode);
        const direct = paths[`${road ? 'road--' : ''}${route.from}-${route.to}`];
        const rev = road ? null : paths[`${route.to}-${route.from}`];
        if (direct && direct.length) linePoints = direct.map(p => [p[0], p[1]]);
        else if (rev && rev.length) linePoints = rev.map(p => [p[0], p[1]]).reverse();
      }

      // prefer explicit points if provided
      if (!linePoints && route.points && Array.isArray(route.points) && route.points.length) {
        linePoints = route.points.map(p => Array.isArray(p) ? [p[0], p[1]] : [p.lat, p.lng]);
      }

      // fallback: geodesic interpolation
      if (!linePoints) {
        if (isRoadMode(route.mode)) {
          console.warn(`Missing stored road geometry for ${route.from} -> ${route.to}; using a great-circle line.`);
        }
        linePoints = interpolateGreatCircle(from.lat, from.lng, to.lat, to.lng);
      }

      // if routeDist still zero and there are points, compute along-polyline distance
      if (!routeDist) {
        for (let i = 1; i < linePoints.length; i++) {
          const a = linePoints[i-1];
          const b = linePoints[i];
          routeDist += haversine(a[0], a[1], b[0], b[1]);
        }
      }

      const poly = L.polyline(linePoints, {
        color: route.color || modeColors[route.mode] || '#4f7d76',
        weight: 3,
        opacity: 0.8,
        pane: 'routePane'
      }).addTo(map);

      const displayDist = (typeof route.distance_km === 'number' && isFinite(route.distance_km)) ? route.distance_km : routeDist;

        poly.bindTooltip(`${nf(displayDist)} km`, {
        permanent: false,
        direction: 'center',
        className: 'route-tooltip'
      });
      poly.on('mouseover', function(e) { this.openTooltip(e.latlng); });
      poly.on('mousemove', function(e) { this.setTooltipLatLng(e.latlng); });
      poly.on('mouseout', function() { this.closeTooltip(); });
      // directional arrows spaced evenly along the route (roughly one per 100 km, at least 1)
      try {
        if (linePoints && linePoints.length >= 2) {
          const cum = [0];
          for (let i = 1; i < linePoints.length; i++) {
            cum.push(cum[i - 1] + haversine(linePoints[i-1][0], linePoints[i-1][1], linePoints[i][0], linePoints[i][1]));
          }
          const total = cum[cum.length - 1];
          const count = Math.min(10, Math.max(1, Math.ceil(total / 100)));
          const arrowColor = route.color || modeColors[route.mode] || '#4f7d76';
          for (let k = 0; k < count; k++) {
            const target = total * (k + 0.5) / count;
            let i = 1;
            while (i < cum.length - 1 && cum[i] < target) i++;
            const pA = linePoints[i - 1];
            const pB = linePoints[i];
            const seg = cum[i] - cum[i - 1];
            const t = seg > 0 ? (target - cum[i - 1]) / seg : 0;
            const lat = pA[0] + (pB[0] - pA[0]) * t;
            const lng = pA[1] + (pB[1] - pA[1]) * t;
            // bearing clockwise from north; scale longitude by cos(lat) so the angle matches the map
            const angle = Math.atan2((pB[1] - pA[1]) * Math.cos(lat * Math.PI / 180), pB[0] - pA[0]) * 180 / Math.PI;
            const arrowHtml = `<div style="width:0;height:0;border-left:6px solid transparent;border-right:6px solid transparent;border-bottom:10px solid ${arrowColor};transform:rotate(${angle}deg);filter:drop-shadow(0 0 1px #fff);"></div>`;
            const arrowIcon = L.divIcon({ className: 'route-arrow-icon', html: arrowHtml, iconSize: [12, 12], iconAnchor: [6, 6] });
            L.marker([lat, lng], { icon: arrowIcon, interactive: false, keyboard: false }).addTo(map);
          }
        }
      } catch (e) {
        console.warn('Failed to render route arrows', e);
      }
    }

    // fire off rendering for all routes
    for (const route of mapData.routes) {
      renderRoute(route);
    }

    const locationMarkerLayer = L.layerGroup().addTo(map);
    const locationMarkers = [];

    visibleLocations.forEach((loc, vindex) => {
      // find index among all locations (for home detection) and among visible (for week numbering)
      const indexAll = allLocations.findIndex(l => l.id === loc.id);
      // Week label: prefer an explicit `weeks` array (may contain multiple weeks),
      // fall back to a singular `week` property, else use the visible index.
      let weekLabel;
      if (Array.isArray(loc.weeks) && loc.weeks.length) {
        weekLabel = loc.weeks.join(', ');
      } else if (loc.week) {
        weekLabel = (String(loc.week).match(/\d+/) || [loc.week])[0];
      } else {
        weekLabel = String(vindex);
      }
      const labelText = loc.label || loc.name || loc.id.replace(/[-_]/g, ' ').replace(/\b\w/g, c => c.toUpperCase());
      // consider home the very first entry in the full locations list
      const isHome = indexAll === 0 || weekLabel === '0';
      const hasMultipleWeeks = Array.isArray(loc.weeks) && loc.weeks.length > 1;
      const markerWidth = hasMultipleWeeks ? 44 : 24;
      const markerHeight = 24;
      const markerIcon = L.divIcon({
          html: `
              <div class="map-marker">
                <span class="map-marker-dot${isHome ? ' zero' : ''}${hasMultipleWeeks ? ' multiple-weeks' : ''}" ${isHome ? '' : `style="background:${markerColor}"`}>${weekLabel}</span>
              </div>
            `,
          className: 'map-marker-wrapper',
          iconSize: [markerWidth, markerHeight],
          iconAnchor: [markerWidth / 2, markerHeight / 2]
        });

      const marker = L.marker([loc.lat, loc.lng], {
        icon: markerIcon,
        riseOnHover: true,
        pane: 'weekNodePane'
      });

      marker.bindTooltip(`${labelText}<br>Uke ${weekLabel}<br>Trykk for å se bilder`, {
        direction: 'top',
        offset: [0, -8]
      });
      const galleryUrl = new URL("{{ '/galleri/' | relative_url }}", window.location.origin);
      galleryUrl.searchParams.set('city', labelText);
      marker.bindPopup(`<strong>${labelText}</strong><br>Uke ${weekLabel}<br><a href="${galleryUrl.pathname}${galleryUrl.search}">Se bildene fra ${labelText}</a>`);
      locationMarkers.push({ location: loc, marker, labelText, weekLabel });
    });

    function renderLocationMarkers() {
      locationMarkerLayer.clearLayers();
      const zoom = map.getZoom();
      const projected = locationMarkers.map(item => map.project(item.marker.getLatLng(), zoom));
      const parents = locationMarkers.map((_, index) => index);
      const find = index => {
        while (parents[index] !== index) {
          parents[index] = parents[parents[index]];
          index = parents[index];
        }
        return index;
      };
      const join = (a, b) => {
        const rootA = find(a);
        const rootB = find(b);
        if (rootA !== rootB) parents[rootB] = rootA;
      };
      const clusterRadius = 48;
      const clusterRadiusSquared = clusterRadius * clusterRadius;

      for (let i = 0; i < projected.length; i++) {
        for (let j = i + 1; j < projected.length; j++) {
          const dx = projected[i].x - projected[j].x;
          const dy = projected[i].y - projected[j].y;
          if (dx * dx + dy * dy <= clusterRadiusSquared) join(i, j);
        }
      }

      const groups = new Map();
      locationMarkers.forEach((item, index) => {
        const root = find(index);
        if (!groups.has(root)) groups.set(root, []);
        groups.get(root).push({ ...item, point: projected[index] });
      });

      groups.forEach(members => {
        if (members.length === 1) {
          locationMarkerLayer.addLayer(members[0].marker);
          return;
        }

        const weekLabels = [...new Set(members.flatMap(member => member.weekLabel.split(',').map(week => week.trim())))]
          .sort((a, b) => Number(a) - Number(b));
        const weekLabel = weekLabels.join(', ');
        const center = L.point(
          members.reduce((sum, member) => sum + member.point.x, 0) / members.length,
          members.reduce((sum, member) => sum + member.point.y, 0) / members.length
        );
        const clusterSize = 30 + 2 * Math.log2(members.length / 2);
        const clusterIcon = L.divIcon({
          className: 'map-cluster-wrapper',
          html: `<span class="map-cluster" style="--cluster-size:${clusterSize}px">${weekLabel}</span>`,
          iconSize: null
        });
        const cluster = L.marker(map.unproject(center, zoom), {
          icon: clusterIcon,
          pane: 'weekNodePane'
        });
        const names = members.map(member => member.labelText).join(', ');
        cluster.bindTooltip(`${names}<br>Uke ${weekLabel}<br>Trykk for å zoome inn`, {
          direction: 'top'
        });
        cluster.on('click', () => {
          const bounds = L.latLngBounds(members.map(member => member.marker.getLatLng()));
          map.fitBounds(bounds, {
            padding: [40, 40],
            maxZoom: Math.min(18, map.getZoom() + 3)
          });
        });
        locationMarkerLayer.addLayer(cluster);
      });
    }

    renderLocationMarkers();
    map.on('zoomend', renderLocationMarkers);

  });
</script>

<!-- Statistics panel (always visible) -->
<style>
  .map-stats { margin-top:1rem; display:block }
  .map-stats table { width:100%; border-collapse:collapse }
  .map-stats th, .map-stats td { text-align:left; padding:6px 8px; border-bottom:1px solid rgba(0,0,0,0.04) }
  .route-arrow-icon { pointer-events: none; }
  .route-arrow-icon div { transform-origin: center; }
</style>

<div class="map-stats" id="mapStats">
  <h3>Statistikk</h3>
  <div id="statsSummary">Laster statistikk…</div>
  <div id="statsList">Laster steder…</div>
</div>

<script>
  (function () {
    // compute stats once DOM and data available
    document.addEventListener('DOMContentLoaded', () => {
      try {
        const locations = window.mapData && window.mapData.locations ? window.mapData.locations : [];
        const routes = window.mapData && window.mapData.routes ? window.mapData.routes : [];
        const isRoadMode = mode => /bil|car|bus|scooter/i.test(String(mode || ''));

        function haversine(lat1, lon1, lat2, lon2) {
          const R = 6371; // km
          const toRad = v => v * Math.PI / 180;
          const dLat = toRad(lat2 - lat1);
          const dLon = toRad(lon2 - lon1);
          const a = Math.sin(dLat/2) * Math.sin(dLat/2) + Math.cos(toRad(lat1)) * Math.cos(toRad(lat2)) * Math.sin(dLon/2) * Math.sin(dLon/2);
          const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1-a));
          return R * c;
        }

        const summary = {};
        // Exclude the first location (home) from city/country counts
        const countedLocations = locations.slice(1).filter(location =>
          !(location.ghost && !String(location.country || '').trim())
        );
        summary.cities = Math.max(0, countedLocations.length);
        summary.routes = routes.length;

        // Distance metrics use saved distances or locally available geometry.
        const distances = [];
        routes.forEach(r => {
          const from = locations.find(l => l.id === r.from);
          const to = locations.find(l => l.id === r.to);
          if (!from || !to) return;
          // prefer explicit override
          if (typeof r.distance_km === 'number' && isFinite(r.distance_km)) {
            distances.push({ d: r.distance_km, from: r.from, to: r.to, mode: r.mode });
            return;
          }
          // special-case Bergen -> Bangkok to route via Munich geodesics
          if (r.from === 'bergen' && r.to === 'bangkok') {
            const munich = { lat: 48.1351, lng: 11.5820 };
            const d1 = haversine(from.lat, from.lng, munich.lat, munich.lng);
            const d2 = haversine(munich.lat, munich.lng, to.lat, to.lng);
            distances.push({ d: d1 + d2, from: r.from, to: r.to, mode: r.mode });
            return;
          }
          const paths = window.mapData.routePaths || {};
          const road = isRoadMode(r.mode);
          const stored = paths[`${road ? 'road--' : ''}${r.from}-${r.to}`] ||
            (!road && paths[`${r.to}-${r.from}`]);
          const geometry = r.points && r.points.length ? r.points : stored;
          if (geometry && Array.isArray(geometry) && geometry.length) {
            const pts = geometry.map(p => Array.isArray(p) ? [p[0], p[1]] : [p.lat, p.lng]);
            let s = 0;
            for (let i = 1; i < pts.length; i++) s += haversine(pts[i-1][0], pts[i-1][1], pts[i][0], pts[i][1]);
            distances.push({ d: s, from: r.from, to: r.to, mode: r.mode });
            return;
          }
          if (road) {
            console.warn(`Missing stored road geometry and distance for ${r.from} -> ${r.to}; using straight-line distance.`);
          }
          // fallback: straight haversine between endpoints
          const d = haversine(from.lat, from.lng, to.lat, to.lng);
          distances.push({ d, from: r.from, to: r.to, mode: r.mode });
        });

        const reportedWalkingDistances = (window.mapData.weeklyWalkingDistances || [])
          .map(value => {
            if (typeof value === 'number') return value;
            if (typeof value !== 'string') return null;
            const normalized = value.trim().replace(',', '.');
            return /^\d+(?:\.\d+)?$/.test(normalized) ? Number(normalized) : null;
          })
          .filter(distance => typeof distance === 'number' && Number.isFinite(distance) && distance >= 0);
        const walkingDistanceKm = reportedWalkingDistances.reduce((sum, distance) => sum + distance, 0);
        const totalDistanceKm = distances.reduce((s, x) => s + x.d, 0) + walkingDistanceKm;
        summary.totalDistanceKm = totalDistanceKm;

        // bounding box and centroid
        if (locations.length) {
          const lats = locations.map(l=>l.lat);
          const lngs = locations.map(l=>l.lng);
          summary.bounds = { minLat: Math.min(...lats), maxLat: Math.max(...lats), minLng: Math.min(...lngs), maxLng: Math.max(...lngs) };
          summary.centroid = { lat: lats.reduce((a,b)=>a+b,0)/lats.length, lng: lngs.reduce((a,b)=>a+b,0)/lngs.length };
        }

        // estimate countries primarily from `country` field in map.yml, else fall back to parsing `label`
        const countries = new Set();
        let unknownCountries = 0;
        countedLocations.forEach(l => {
          if (l.country && String(l.country).trim()) {
            countries.add(String(l.country).trim());
            return;
          }
          if (l.label && l.label.includes(',')) {
            const parts = l.label.split(',').map(s=>s.trim()).filter(Boolean);
            if (parts.length) {
              const country = parts[parts.length-1];
              countries.add(country);
            } else {
              unknownCountries++;
            }
            return;
          }
          unknownCountries++;
        });
        summary.estimatedCountries = countries.size;
        summary.unknownCountryLabels = unknownCountries;

        // distances from home (first location)
        const home = locations[0];
        if (home) {
          const distFromHome = locations.map(l => ({ id: l.id, label: l.label, d: haversine(home.lat, home.lng, l.lat, l.lng) }));
          distFromHome.sort((a,b)=>b.d-a.d);
          summary.farthest = distFromHome.slice(0,5);
        }

        // render simplified summary HTML (user requested only three labels)
        const el = document.getElementById('statsSummary');
        const nbFmt = new Intl.NumberFormat('nb-NO', { maximumFractionDigits: 0 });
        const roundWhole = value => Math.round(value);
        const earthCircumferenceFmt = new Intl.NumberFormat('nb-NO', { minimumFractionDigits: 2, maximumFractionDigits: 2 });
        const nf = v => typeof v === 'number' ? nbFmt.format(roundWhole(v)) : v;
        const antalLand = summary.estimatedCountries;
        const antalByer = summary.cities;
        const distanseReist = summary.totalDistanceKm;
        const totalDistanceRounded = roundWhole(distanseReist);

        // compute per-mode distances
        const modeSums = {};
        distances.forEach(x => {
          const m = x.mode ? String(x.mode).trim() : 'Annet';
          modeSums[m] = (modeSums[m] || 0) + (Number(x.d) || 0);
        });

        // preferred display order
        const order = ['Fly', 'Bil', 'Tog', 'Buss', 'Scooter', 'Båt'];
        const modesToShow = [];
        // add known modes from order if present
        order.forEach(m => { if (modeSums[m]) modesToShow.push(m); });
        // add any other modes
        Object.keys(modeSums).forEach(m => { if (!modesToShow.includes(m)) modesToShow.push(m); });

        // build list of key/value pairs then render into table with two pairs per row
        const pairs = [];
        pairs.push(['Antall land', String(antalLand)]);
        pairs.push(['Antall byer', String(antalByer)]);
        modesToShow.forEach(m => {
          const modeLabel = m.toLowerCase();
          if (m === 'Båt') {
            const boatDistanceKm = modeSums[m];
            const boatDistanceNmi = boatDistanceKm / 1.852;
            pairs.push([`Distanse ${modeLabel}`, `${nf(boatDistanceKm)} km = ${nbFmt.format(roundWhole(boatDistanceNmi))} nmi`]);
          } else {
            pairs.push([`Distanse ${modeLabel}`, `${nf(modeSums[m])} km`]);
          }
        });
        if (reportedWalkingDistances.length) {
          pairs.push(['Distanse gått', `${nf(walkingDistanceKm)} km`]);
        }
        pairs.push(['Total distanse', `${nbFmt.format(totalDistanceRounded)} km = ${earthCircumferenceFmt.format(totalDistanceRounded / 40075)} ganger rundt jorden`]);

        let html = `<table>`;
        for (let i = 0; i < pairs.length; i += 2) {
          const a = pairs[i];
          const b = pairs[i+1];
          html += '<tr>';
          html += `<th>${a[0]}</th><td>${a[1]}</td>`;
          if (b) html += `<th>${b[0]}</th><td>${b[1]}</td>`;
          else html += `<th></th><td></td>`;
          html += '</tr>';
        }
        html += `</table>`;
        el.innerHTML = html;
        // hide legend items for modes with zero distance
        const legendItems = document.querySelectorAll('.map-legend-item[data-mode]');
        legendItems.forEach(elm => {
          const m = elm.getAttribute('data-mode');
          if (!m) return;
          if (!modeSums[m] || modeSums[m] === 0) elm.style.display = 'none';
          else elm.style.display = '';
        });
        // Render full grouped list of countries -> cities (excluding first/home)
        try {
          const listEl = document.getElementById('statsList');
          const groups = {};
          countedLocations.forEach(l => {
            const country = (l.country && String(l.country).trim()) || (l.label && l.label.split(',').pop().trim()) || 'Ukjent';
            if (!groups[country]) groups[country] = new Set();
            const cityLabel = l.label || l.id;
            groups[country].add(cityLabel);
          });
          // Convert to sorted arrays
          const countryNames = Object.keys(groups).sort((a,b)=>a.localeCompare(b, 'nb') );
          let listHtml = '<h4>Steder etter land</h4>';
          listHtml += '<div class="places-list">';
          countryNames.forEach(cn => {
            const cities = Array.from(groups[cn]).sort((a,b)=>a.localeCompare(b, 'nb'));
            const countryClass = cn === 'Japan' ? 'country-group country-group-japan' : 'country-group';
            listHtml += `<div class="${countryClass}"><strong>${cn}</strong><ul>`;
            cities.forEach(ct => { listHtml += `<li>${ct}</li>`; });
            listHtml += '</ul></div>';
          });
          listHtml += '</div>';
          listEl.innerHTML = listHtml;
        } catch (e) {
          console.warn('Failed to render places list', e);
        }
      } catch (e) {
        const el = document.getElementById('statsSummary');
        el.textContent = 'Kunne ikke beregne statistikk: ' + e.message;
      }
    });
  })();
</script>
