<script>
// @ts-nocheck

  let svgElement;

  // 1. PRESET DATA (Updated with your custom setups)
  const presets = {
    '6on': {
      nodes: [
        { id: '1', x: 200, y: 320, player: 'Tim', serveSpot: true },
        { id: '2', x: 80, y: 320, player: 'Paige' },
        { id: '3', x: 80, y: 150, player: 'Hailey' },
        { id: '4', x: 200, y: 150, player: 'Rick' },
        { id: '5', x: 320, y: 150, player: 'Dean' },
        { id: '6', x: 320, y: 320, player: 'Tucker' },
        { id: '7', x: 60, y: 550, player: 'Angel' },
        { id: '8', x: 160, y: 550, player: 'Kellie' },
        { id: '9', x: 280, y: 550, player: 'Jackson' }
      ],
      links: [
        { from: '1', to: '2' }, { from: '2', to: '3' }, 
        { from: '3', to: '4' }, { from: '4', to: '5' },
        { from: '5', to: '6' }, { from: '6', to: '9' },
        { from: '9', to: '8' }, { from: '8', to: '7' },
        { from: '7', to: '1' }
      ]
    },
    '4on': {
      nodes: [
        { id: '1', x: 200, y: 360, player: 'Tim', serveSpot: true },
        { id: '2', x: 50, y: 235, player: 'Paige' },
        { id: '3', x: 200, y: 100, player: 'Hailey' },
        { id: '4', x: 350, y: 235, player: 'Rick' },
        { id: '5', x: 350, y: 550, player: 'Dean' },
        { id: '6', x: 275, y: 675, player: 'Tucker' },
        { id: '7', x: 50, y: 550, player: 'Angel' },
        { id: '8', x: 125, y: 675, player: 'Kellie' },
        { id: '9', x: 200, y: 550, player: 'Jackson' }
      ],
      links: [
        { from: '1', to: '2' }, { from: '2', to: '3' }, 
        { from: '3', to: '4' }, { from: '4', to: '5' },
        { from: '5', to: '6' }, { from: '6', to: '9' },
        { from: '9', to: '8' }, { from: '8', to: '7' },
        { from: '7', to: '1' }
      ]
    },
    '2on': {
      nodes: [
        { id: '1', x: 120, y: 250, player: 'Sarah' },
        { id: '2', x: 280, y: 250, player: 'Mike', serveSpot: true },
        { id: '3', x: 120, y: 550, player: 'Alex' },
        { id: '4', x: 280, y: 550, player: 'Jessica' }
      ],
      links: [
        { from: '1', to: '2' }, { from: '2', to: '3' }, 
        { from: '3', to: '4' }, { from: '4', to: '1' }
      ]
    }
  };

  let nodes = JSON.parse(JSON.stringify(presets['6on'].nodes));
  let links = JSON.parse(JSON.stringify(presets['6on'].links));
  let selectedPreset = '6on';

  // 2. INTERACTION STATE
  let mode = 'move'; 
  let draggingNode = null;
  let linkingFrom = null;
  let hoveredTargetId = null; 
  
  let editingNode = null;
  let editNameValue = "";
  let editServeSpotValue = false;

  let showRoster = false;
  let pointerX = 0;
  let pointerY = 0;

  function autofocus(el) { el.focus(); }

  // 3. CORE LOGIC
  function loadPreset(type) {
    const preset = presets[type];
    const currentNames = nodes.map(n => n.player);
    
    nodes = preset.nodes.map((n, i) => ({
      ...n,
      player: currentNames[i] || n.player 
    }));
    links = JSON.parse(JSON.stringify(preset.links));
  }

  function rotateLineup() {
    const nextPlayers = {};
    nodes.forEach(n => { nextPlayers[n.id] = n.player; });
    links.forEach(link => {
      const fromNode = nodes.find(n => n.id === link.from);
      if (fromNode) nextPlayers[link.to] = fromNode.player;
    });
    nodes = nodes.map(n => ({ ...n, player: nextPlayers[n.id] }));
  }

  function getServingOrder() {
    let roster = [];
    let startNode = nodes.find(n => n.serveSpot) || nodes[0];
    if (!startNode) return roster;

    let currentId = startNode.id;
    let visited = new Set();

    while (currentId && !visited.has(currentId)) {
      let node = nodes.find(n => n.id === currentId);
      if (!node) break;
      
      roster.push(node);
      visited.add(currentId);

      let prevLink = links.find(l => l.to === currentId);
      currentId = prevLink ? prevLink.from : null;
    }

    nodes.forEach(n => {
      if (!visited.has(n.id)) roster.push(n);
    });

    return roster;
  }

  // New function for updating names directly from the roster view
  function updateRosterName(id, newName) {
    nodes = nodes.map(n => n.id === id ? { ...n, player: newName } : n);
  }

  function getSVGCoordinates(e) {
    if (!svgElement) return { x: 0, y: 0 };
    const pt = svgElement.createSVGPoint();
    pt.x = e.clientX; pt.y = e.clientY;
    return pt.matrixTransform(svgElement.getScreenCTM().inverse());
  }

  // 4. EVENT HANDLERS
  function handleNodePointerDown(e, node) {
    if (mode === 'move') {
      draggingNode = node;
      if (e.target && e.target.setPointerCapture) e.target.setPointerCapture(e.pointerId); 
    } 
    else if (mode === 'link') {
      if (!linkingFrom) linkingFrom = node;
      else finishLink(node.id);
    } 
    else if (mode === 'edit') {
      editingNode = node;
      editNameValue = node.player;
      editServeSpotValue = !!node.serveSpot;
    } 
    else if (mode === 'erase') {
      nodes = nodes.filter(n => n.id !== node.id);
      links = links.filter(l => l.from !== node.id && l.to !== node.id);
    }
  }

  function handleNodeKeyDown(e, node) {
    if (e.key === 'Enter' || e.key === ' ') {
      e.preventDefault();
      handleNodePointerDown(e, node);
    }
  }

  function handlePointerMove(e) {
    if (!svgElement) return;
    const coords = getSVGCoordinates(e);
    pointerX = coords.x; pointerY = coords.y;

    if (draggingNode && mode === 'move') {
      nodes = nodes.map(n => n.id === draggingNode.id ? { ...n, x: pointerX, y: pointerY } : n);
    }

    if (mode === 'link' && linkingFrom) {
      let snapFound = null;
      for (let n of nodes) {
        if (n.id === linkingFrom.id) continue;
        let dx = n.x - pointerX; let dy = n.y - pointerY;
        if (Math.sqrt(dx*dx + dy*dy) < 60) { snapFound = n.id; break; }
      }
      hoveredTargetId = snapFound;
    }
  }

  function handlePointerUp() {
    draggingNode = null;
    if (mode === 'link' && linkingFrom && hoveredTargetId) {
      finishLink(hoveredTargetId);
    }
  }

  function finishLink(targetId) {
    if (linkingFrom && linkingFrom.id !== targetId) {
      links = links.filter(l => l.from !== linkingFrom.id);
      links = [...links, { from: linkingFrom.id, to: targetId }];
    }
    linkingFrom = null;
    hoveredTargetId = null;
  }

  function deleteLink(linkToRemove) {
    if (mode === 'erase') links = links.filter(l => l !== linkToRemove);
  }

  function handleLinkKeyDown(e, linkToRemove) {
    if (e.key === 'Enter' || e.key === ' ') { e.preventDefault(); deleteLink(linkToRemove); }
  }

  function savePlayerName() {
    if (editingNode) {
      nodes = nodes.map(n => {
        if (n.id === editingNode.id) {
          return { ...n, player: editNameValue, serveSpot: editServeSpotValue };
        }
        if (editServeSpotValue && n.id !== editingNode.id) {
          return { ...n, serveSpot: false };
        }
        return n;
      });
    }
    editingNode = null;
  }

  function addNode() {
    nodes = [...nodes, { id: Date.now().toString(), x: 200, y: 650, player: 'New' }];
    mode = 'move'; 
  }
</script>

<svelte:window on:keydown={(e) => { if (e.key === 'Escape') { editingNode = null; showRoster = false; } }} />

<div class="app-container">
  <!-- Expanded Top Bar for Presets and Actions -->
  <div class="top-controls">
    <div class="controls-row">
      <button on:click={rotateLineup} class="rotate-btn">Next Rotation ↻</button>
      <button on:click={() => showRoster = true} class="icon-btn roster-btn">📋 List</button>
    </div>
    
    <div class="controls-row">
      <select bind:value={selectedPreset} on:change={(e) => loadPreset(e.target.value)} class="preset-select">
        <option value="6on">Court Layout: 6 on</option>
        <option value="4on">Court Layout: 4 on</option>
        <option value="2on">Court Layout: 2 on</option>
      </select>

      {#if mode === 'link'}
        <button on:click={() => links = links.slice(0, -1)} class="icon-btn">↩️</button>
        <button on:click={() => links = []} class="icon-btn danger">Clear</button>
      {:else if mode === 'move' || mode === 'edit'}
        <button on:click={addNode} class="icon-btn success">➕ Add</button>
      {/if}
    </div>
  </div>

  <!-- SVG Court -->
  <div class="court-wrapper">
    <svg 
      bind:this={svgElement}
      viewBox="0 0 400 800" 
      class="court"
      role="application"
      aria-label="Volleyball Court Designer"
      on:pointermove={handlePointerMove}
      on:pointerup={handlePointerUp}
      on:pointerleave={handlePointerUp}
    >
      <defs>
        <marker id="arrow" viewBox="0 0 10 10" refX="24" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
          <path d="M 0 0 L 10 5 L 0 10 z" fill="#333" />
        </marker>
        <marker id="arrow-success" viewBox="0 0 10 10" refX="24" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
          <path d="M 0 0 L 10 5 L 0 10 z" fill="#10b981" />
        </marker>
        <marker id="arrow-danger" viewBox="0 0 10 10" refX="24" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
          <path d="M 0 0 L 10 5 L 0 10 z" fill="#ef4444" />
        </marker>
      </defs>

      <rect x="0" y="50" width="400" height="10" fill="#333" />
      <text x="200" y="40" text-anchor="middle" fill="#666" font-size="12" font-weight="bold">NET</text>
      
      <line x1="0" y1="450" x2="400" y2="450" stroke="#999" stroke-width="2" stroke-dasharray="8,8" />
      <text x="200" y="475" text-anchor="middle" fill="#666" font-size="12" font-weight="bold">BENCH AREA</text>

      <!-- Links -->
      {#each links as link}
        {@const startNode = nodes.find(n => n.id === link.from)}
        {@const endNode = nodes.find(n => n.id === link.to)}
        {#if startNode && endNode}
          <g class="saved-link">
            <line x1={startNode.x} y1={startNode.y} x2={endNode.x} y2={endNode.y} stroke="transparent" stroke-width="24" role="button" tabindex={mode === 'erase' ? "0" : "-1"} on:pointerdown={() => deleteLink(link)} on:keydown={(e) => handleLinkKeyDown(e, link)}/>
            <line x1={startNode.x} y1={startNode.y} x2={endNode.x} y2={endNode.y} stroke={mode === 'erase' ? '#ef4444' : '#333'} stroke-width="3" marker-end={mode === 'erase' ? 'url(#arrow-danger)' : 'url(#arrow)'} pointer-events="none" />
          </g>
        {/if}
      {/each}

      {#if mode === 'link' && linkingFrom}
        {@const snapNode = nodes.find(n => n.id === hoveredTargetId)}
        <line x1={linkingFrom.x} y1={linkingFrom.y} x2={snapNode ? snapNode.x : pointerX} y2={snapNode ? snapNode.y : pointerY} stroke={snapNode ? "#10b981" : "#007bff"} stroke-width="3" stroke-dasharray="5,5" marker-end={snapNode ? "url(#arrow-success)" : "url(#arrow)"} pointer-events="none"/>
      {/if}

      <!-- Nodes -->
      {#each nodes as node (node.id)}
        <g 
          class="node-group mode-{mode}"
          transform="translate({node.x}, {node.y})"
          role="button" tabindex="0" aria-label="{node.player}"
          on:pointerdown={(e) => handleNodePointerDown(e, node)}
          on:keydown={(e) => handleNodeKeyDown(e, node)}
        >
          <circle r="32" fill="white" stroke={hoveredTargetId === node.id ? "#10b981" : linkingFrom?.id === node.id ? "#007bff" : mode === 'erase' ? "#ef4444" : "#333"} stroke-width="3" />
          <text y="5" text-anchor="middle" class="player-name">{node.player}</text>
          
          {#if node.serveSpot}
            <text x="24" y="-22" font-size="22" pointer-events="none">⭐</text>
          {/if}

          {#if mode === 'edit'}
            <circle r="32" fill="rgba(0, 123, 255, 0.1)" stroke="#007bff" stroke-width="2" stroke-dasharray="4,4" pointer-events="none"/>
          {/if}
          {#if mode === 'erase'}
            <circle r="32" fill="rgba(239, 68, 68, 0.1)" stroke="none" pointer-events="none"/>
            <text y="5" text-anchor="middle" fill="#ef4444" font-size="28" opacity="0.3" pointer-events="none">✗</text>
          {/if}
        </g>
      {/each}
    </svg>
  </div>

  <!-- Bottom Navigation -->
  <div class="bottom-nav">
    <label class="nav-item {mode === 'move' ? 'active' : ''}">
      <input type="radio" bind:group={mode} value="move" on:change={() => linkingFrom = null}> ✋ Move
    </label>
    <label class="nav-item {mode === 'link' ? 'active' : ''}">
      <input type="radio" bind:group={mode} value="link"> ↗️ Order
    </label>
    <label class="nav-item {mode === 'edit' ? 'active' : ''}">
      <input type="radio" bind:group={mode} value="edit" on:change={() => linkingFrom = null}> ✏️ Edit
    </label>
    <label class="nav-item {mode === 'erase' ? 'active delete-tab' : ''}">
      <input type="radio" bind:group={mode} value="erase" on:change={() => linkingFrom = null}> 🗑️ Erase
    </label>
  </div>

  <!-- Modals -->
  
  <!-- Edit Node Modal -->
  {#if editingNode}
    <div class="modal-backdrop" role="presentation" on:click={() => editingNode = null}>
      <!-- svelte-ignore a11y_interactive_supports_focus -->
      <div class="modal" role="dialog" aria-modal="true" on:click|stopPropagation on:keydown|stopPropagation>
        <h3>Edit Player</h3>
        <input type="text" bind:value={editNameValue} use:autofocus on:keydown={(e) => e.key === 'Enter' && savePlayerName()} />
        
        <label class="checkbox-label">
          <input type="checkbox" bind:checked={editServeSpotValue}>
          ⭐ Mark as Serving Position
        </label>

        <div class="modal-actions">
          <button on:click={() => editingNode = null} class="cancel-btn">Cancel</button>
          <button on:click={savePlayerName} class="save-btn">Save</button>
        </div>
      </div>
    </div>
  {/if}

  <!-- Editable Roster/Serving Order Modal -->
  {#if showRoster}
    <div class="modal-backdrop" role="presentation" on:click={() => showRoster = false}>
      <!-- svelte-ignore a11y_interactive_supports_focus -->
      <!-- svelte-ignore a11y_click_events_have_key_events -->
      <div class="modal roster-modal" role="dialog" aria-modal="true" on:click|stopPropagation>
        <h3>Serving Order</h3>
        <p class="subtitle">Edit names below to update your roster.</p>
        
        <ol class="roster-list">
          {#each getServingOrder() as node (node.id)}
            <li>
              <div class="roster-item-row">
                <input 
                  type="text" 
                  class="roster-inline-input"
                  value={node.player} 
                  on:input={(e) => updateRosterName(node.id, e.target.value)}
                />
                <div class="roster-badges">
                  {#if node.serveSpot} <span class="badge server">⭐ Server</span> {/if}
                  {#if node.y > 450} <span class="badge bench">Bench</span> {/if}
                </div>
              </div>
            </li>
          {/each}
        </ol>

        <div class="modal-actions">
          <button on:click={() => showRoster = false} class="save-btn" style="width:100%">Close</button>
        </div>
      </div>
    </div>
  {/if}
</div>

<style>
  :global(html), :global(body) {
    margin: 0; padding: 0; width: 100%; height: 100%;
    overflow: hidden;
    font-family: system-ui, -apple-system, sans-serif;
    background-color: #f4f4f9;
  }

  .app-container { display: flex; flex-direction: column; height: 100vh; height: 100dvh; }

  .top-controls {
    background: white; box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    z-index: 10; padding: 12px; display: flex; flex-direction: column; gap: 10px;
  }
  .controls-row { display: flex; gap: 10px; align-items: center; }

  .preset-select {
    flex: 1; padding: 10px; border-radius: 8px; border: 1px solid #cbd5e1;
    font-size: 15px; font-weight: 500; color: #334155; background-color: #f8fafc;
  }

  button { border: none; border-radius: 8px; font-weight: bold; cursor: pointer; }
  .rotate-btn { background-color: #2563eb; color: white; padding: 12px 16px; font-size: 16px; flex: 1; }
  .rotate-btn:active { background-color: #1d4ed8; }
  
  .icon-btn { padding: 10px 14px; background: #f1f5f9; color: #334155; font-size: 14px; white-space: nowrap; }
  .roster-btn { background: #64748b; color: white; }
  .icon-btn.danger { background: #fee2e2; color: #ef4444; }
  .icon-btn.success { background: #d1fae5; color: #059669; }

  /* Desktop height fix implemented here */
  .court-wrapper {
    flex: 1; overflow: hidden; background-color: #ffe8cc;
    border-top: 4px solid #ff9900; border-bottom: 4px solid #ff9900;
    display: flex; justify-content: center; align-items: center;
    padding: 10px; box-sizing: border-box;
  }
  .court { 
    width: 100%; max-width: 500px; height: 100%; max-height: 100%; 
    touch-action: none; outline: none; 
  }

  .player-name { font-weight: bold; font-size: 14px; user-select: none; pointer-events: none; }
  .node-group { outline: none; }
  .node-group:focus circle { stroke: #2563eb; stroke-dasharray: 4,4; } 
  .node-group.mode-move { cursor: grab; }
  .node-group.mode-move:active { cursor: grabbing; }
  .node-group.mode-link { cursor: crosshair; }
  .node-group.mode-edit, .node-group.mode-erase { cursor: pointer; }

  .saved-link { cursor: pointer; outline: none; }
  .saved-link:focus line:nth-child(2) { stroke: #2563eb; stroke-dasharray: 4,4; } 

  .bottom-nav {
    display: flex; background: white; box-shadow: 0 -2px 10px rgba(0,0,0,0.1);
    padding-bottom: env(safe-area-inset-bottom);
  }
  .nav-item {
    flex: 1; text-align: center; padding: 15px 0; font-size: 13px; font-weight: 600; color: #64748b;
    border-top: 3px solid transparent; transition: 0.2s; cursor: pointer;
  }
  .nav-item input { display: none; }
  .nav-item.active { color: #2563eb; border-top-color: #2563eb; background-color: #eff6ff; }
  .nav-item.active.delete-tab { color: #ef4444; border-top-color: #ef4444; background-color: #fef2f2; }

  /* Modals */
  .modal-backdrop {
    position: fixed; top: 0; left: 0; right: 0; bottom: 0;
    background: rgba(0,0,0,0.5); display: flex; align-items: center; justify-content: center; z-index: 100; padding: 20px;
  }
  .modal { background: white; padding: 24px; border-radius: 12px; width: 100%; max-width: 320px; outline: none;}
  .modal h3 { margin: 0 0 5px 0; }
  .subtitle { margin: 0 0 16px 0; font-size: 13px; color: #64748b;}
  
  .modal input[type="text"] {
    width: 100%; padding: 12px; font-size: 16px; border: 2px solid #cbd5e1; border-radius: 6px; box-sizing: border-box; margin-bottom: 15px;
  }
  .modal input:focus { border-color: #2563eb; outline: none; }
  
  .checkbox-label {
    display: flex; align-items: center; gap: 8px; margin-bottom: 20px; font-size: 15px; font-weight: 500; cursor: pointer; color: #334155;
  }
  .checkbox-label input { width: 18px; height: 18px; cursor: pointer; }

  .modal-actions { display: flex; justify-content: flex-end; gap: 10px; }
  .cancel-btn { background: #f1f5f9; color: #475569; padding: 10px 16px;}
  .save-btn { background: #2563eb; color: white; padding: 10px 16px;}

  /* Editable Roster Styles */
  .roster-list {
    margin: 0 0 20px 0; padding-left: 25px; max-height: 50vh; overflow-y: auto; font-size: 16px; color: #0f172a;
  }
  .roster-list li { padding: 8px 0; border-bottom: 1px solid #e2e8f0; }
  .roster-list li:last-child { border-bottom: none; }
  
  .roster-item-row { display: flex; flex-direction: column; gap: 4px; }
  
  /* Strip default input styling for inline look */
  .roster-inline-input {
    border: 1px solid transparent !important;
    background: transparent;
    font-size: 16px; font-weight: 600; color: #0f172a;
    padding: 4px 8px !important; margin: 0 !important;
    border-radius: 4px !important;
  }
  .roster-inline-input:hover { border-color: #e2e8f0 !important; }
  .roster-inline-input:focus { border-color: #2563eb !important; background: white; outline: none;}

  .roster-badges { display: flex; gap: 5px; padding-left: 8px; }
  .badge { font-size: 11px; padding: 3px 6px; border-radius: 6px; font-weight: 600;}
  .badge.server { background: #fef08a; color: #854d0e; }
  .badge.bench { background: #e2e8f0; color: #475569; }
</style>