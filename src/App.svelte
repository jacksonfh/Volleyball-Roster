<script>
// @ts-nocheck

  let svgElement;

  // 1. STATE (Updated for a much larger Bench Area)
  // X goes 0-400 (width), Y now goes 0-800 (height) for extra bench space
  let nodes = [
    { id: '1', x: 80, y: 150, player: 'Tim' },
    { id: '2', x: 200, y: 150, player: 'Paige' },
    { id: '3', x: 320, y: 150, player: 'Haley' },
    { id: '4', x: 80, y: 320, player: 'Rick' },
    { id: '5', x: 200, y: 320, player: 'Dean' },
    { id: '6', x: 320, y: 320, player: 'Tucker' },
    { id: '7', x: 60, y: 550, player: 'Angel' },
    { id: '8', x: 160, y: 550, player: 'Kelly' },
    { id: '9', x: 280, y: 550, player: 'Jackson' }
  ];

  let links = [
    { from: '2', to: '3' }, { from: '3', to: '6' }, 
    { from: '8', to: '7' }, { from: '7', to: '5' },
    { from: '5', to: '4' }, { from: '4', to: '1' },
    { from: '1', to: '2' }, { from: '6', to: '9' }, 
    { from: '9', to: '8' }
  ];

  // 2. INTERACTION STATE
  let mode = 'move'; 
  let draggingNode = null;
  let linkingFrom = null;
  let hoveredTargetId = null; 
  
  let editingNode = null;
  let editNameValue = "";

  let pointerX = 0;
  let pointerY = 0;

  function autofocus(el) {
    el.focus();
  }

  // 3. CORE LOGIC
  function rotateLineup() {
    const nextPlayers = {};
    nodes.forEach(n => { nextPlayers[n.id] = n.player; });
    
    links.forEach(link => {
      const fromNode = nodes.find(n => n.id === link.from);
      if (fromNode) nextPlayers[link.to] = fromNode.player;
    });
    
    nodes = nodes.map(n => ({ ...n, player: nextPlayers[n.id] }));
  }

  function getSVGCoordinates(e) {
    if (!svgElement) return { x: 0, y: 0 };
    const pt = svgElement.createSVGPoint();
    
    pt.x = e.clientX;
    pt.y = e.clientY;
    
    return pt.matrixTransform(svgElement.getScreenCTM().inverse());
  }

  // 4. EVENT HANDLERS
  function handleNodePointerDown(e, node) {
    if (mode === 'move') {
      draggingNode = node;
      if (e.target && e.target.setPointerCapture) {
        e.target.setPointerCapture(e.pointerId); 
      }
    } 
    else if (mode === 'link') {
      if (!linkingFrom) {
        linkingFrom = node;
      } else {
        finishLink(node.id);
      }
    } 
    else if (mode === 'edit') {
      editingNode = node;
      editNameValue = node.player;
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
    pointerX = coords.x;
    pointerY = coords.y;

    if (draggingNode && mode === 'move') {
      nodes = nodes.map(n => n.id === draggingNode.id ? { ...n, x: pointerX, y: pointerY } : n);
    }

    if (mode === 'link' && linkingFrom) {
      let snapFound = null;
      for (let n of nodes) {
        if (n.id === linkingFrom.id) continue;
        let dx = n.x - pointerX;
        let dy = n.y - pointerY;
        if (Math.sqrt(dx*dx + dy*dy) < 60) {
          snapFound = n.id;
          break;
        }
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
    if (mode === 'erase') {
      links = links.filter(l => l !== linkToRemove);
    }
  }

  function handleLinkKeyDown(e, linkToRemove) {
    if (e.key === 'Enter' || e.key === ' ') {
      e.preventDefault();
      deleteLink(linkToRemove);
    }
  }

  function savePlayerName() {
    if (editingNode) {
      nodes = nodes.map(n => n.id === editingNode.id ? { ...n, player: editNameValue } : n);
    }
    editingNode = null;
  }

  function addNode() {
    // Spawns in the middle of the new larger bench area
    nodes = [...nodes, { id: Date.now().toString(), x: 200, y: 650, player: 'New' }];
    mode = 'move'; 
  }
</script>

<svelte:window on:keydown={(e) => { if (e.key === 'Escape') editingNode = null; }} />

<div class="app-container">
  <!-- Top Bar -->
  <div class="top-bar">
    <button on:click={rotateLineup} class="rotate-btn">Next Rotation ↻</button>
    
    {#if mode === 'link'}
      <div class="action-group">
        <button on:click={() => links = links.slice(0, -1)} class="icon-btn">↩️ Undo</button>
        <button on:click={() => links = []} class="icon-btn danger">Clear</button>
      </div>
    {:else if mode === 'move' || mode === 'edit'}
      <button on:click={addNode} class="icon-btn success">➕ Add Player</button>
    {/if}
  </div>

  <!-- Responsive SVG Court (Now taller: 0 0 400 800) -->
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

      <!-- The Net & Expanded Bench Area -->
      <rect x="0" y="50" width="400" height="10" fill="#333" />
      <text x="200" y="40" text-anchor="middle" fill="#666" font-size="12" font-weight="bold">NET</text>
      
      <!-- Moved divider up from 500 to 450 to give the bench more room -->
      <line x1="0" y1="450" x2="400" y2="450" stroke="#999" stroke-width="2" stroke-dasharray="8,8" />
      <text x="200" y="475" text-anchor="middle" fill="#666" font-size="12" font-weight="bold">BENCH AREA</text>

      <!-- Render Links -->
      {#each links as link}
        {@const startNode = nodes.find(n => n.id === link.from)}
        {@const endNode = nodes.find(n => n.id === link.to)}
        {#if startNode && endNode}
          <g class="saved-link">
            <line 
              x1={startNode.x} y1={startNode.y} 
              x2={endNode.x} y2={endNode.y} 
              stroke="transparent" stroke-width="24" 
              role="button"
              tabindex={mode === 'erase' ? "0" : "-1"}
              aria-label="Delete line between {startNode.player} and {endNode.player}"
              on:pointerdown={() => deleteLink(link)} 
              on:keydown={(e) => handleLinkKeyDown(e, link)}
            />
            
            <line x1={startNode.x} y1={startNode.y} x2={endNode.x} y2={endNode.y} 
                  stroke={mode === 'erase' ? '#ef4444' : '#333'} 
                  stroke-width="3" 
                  marker-end={mode === 'erase' ? 'url(#arrow-danger)' : 'url(#arrow)'} 
                  pointer-events="none" />
          </g>
        {/if}
      {/each}

      <!-- Active Drawing Line -->
      {#if mode === 'link' && linkingFrom}
        {@const snapNode = nodes.find(n => n.id === hoveredTargetId)}
        <line 
          x1={linkingFrom.x} y1={linkingFrom.y} 
          x2={snapNode ? snapNode.x : pointerX} 
          y2={snapNode ? snapNode.y : pointerY} 
          stroke={snapNode ? "#10b981" : "#007bff"} 
          stroke-width="3" stroke-dasharray="5,5" 
          marker-end={snapNode ? "url(#arrow-success)" : "url(#arrow)"} 
          pointer-events="none"
        />
      {/if}

      <!-- Render Nodes -->
      {#each nodes as node (node.id)}
        <g 
          class="node-group mode-{mode}"
          transform="translate({node.x}, {node.y})"
          role="button"
          tabindex="0"
          aria-label="{node.player}"
          on:pointerdown={(e) => handleNodePointerDown(e, node)}
          on:keydown={(e) => handleNodeKeyDown(e, node)}
        >
          <circle r="32" fill="white" 
            stroke={
              hoveredTargetId === node.id ? "#10b981" :
              linkingFrom?.id === node.id ? "#007bff" :
              mode === 'erase' ? "#ef4444" : "#333"
            } 
            stroke-width="3" 
          />
          <text y="5" text-anchor="middle" class="player-name">{node.player}</text>
          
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
      <input type="radio" bind:group={mode} value="link"> ↗️ Draw
    </label>
    <label class="nav-item {mode === 'edit' ? 'active' : ''}">
      <input type="radio" bind:group={mode} value="edit" on:change={() => linkingFrom = null}> ✏️ Edit
    </label>
    <label class="nav-item {mode === 'erase' ? 'active delete-tab' : ''}">
      <input type="radio" bind:group={mode} value="erase" on:change={() => linkingFrom = null}> 🗑️ Erase
    </label>
  </div>

  <!-- Edit Name Modal -->
  {#if editingNode}
    <div 
      class="modal-backdrop" 
      role="presentation"
      on:click={() => editingNode = null}
    >
      <!-- svelte-ignore a11y_interactive_supports_focus -->
      <div 
        class="modal" 
        role="dialog" 
        aria-modal="true" 
        aria-labelledby="modal-title"
        on:click|stopPropagation
        on:keydown|stopPropagation
      >
        <h3 id="modal-title">Edit Player</h3>
        <input 
          type="text" 
          bind:value={editNameValue} 
          use:autofocus
          on:keydown={(e) => e.key === 'Enter' && savePlayerName()} 
        />
        <div class="modal-actions">
          <button on:click={() => editingNode = null} class="cancel-btn">Cancel</button>
          <button on:click={savePlayerName} class="save-btn">Save</button>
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

  .app-container {
    display: flex; flex-direction: column;
    height: 100vh; height: 100dvh;
  }

  .top-bar {
    padding: 12px; background: white;
    display: flex; gap: 10px; align-items: center;
    box-shadow: 0 2px 5px rgba(0,0,0,0.1); z-index: 10;
  }

  .action-group { display: flex; gap: 8px; margin-left: auto; }
  button { border: none; border-radius: 8px; font-weight: bold; cursor: pointer; }
  
  .rotate-btn { 
    background-color: #2563eb; color: white; 
    padding: 12px 16px; font-size: 16px; flex: 1;
  }
  .rotate-btn:active { background-color: #1d4ed8; }
  
  .icon-btn { 
    padding: 10px 12px; background: #f1f5f9; color: #334155; font-size: 14px; white-space: nowrap;
  }
  .icon-btn.danger { background: #fee2e2; color: #ef4444; }
  .icon-btn.success { background: #d1fae5; color: #059669; margin-left: auto;}

  .court-wrapper {
    flex: 1; overflow: hidden; background-color: #ffe8cc;
    border-top: 4px solid #ff9900; border-bottom: 4px solid #ff9900;
    display: flex; justify-content: center;
  }

  .court { width: 100%; max-width: 500px; height: 100%; touch-action: none; outline: none; }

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
    display: flex; background: white;
    box-shadow: 0 -2px 10px rgba(0,0,0,0.1);
    padding-bottom: env(safe-area-inset-bottom);
  }

  .nav-item {
    flex: 1; text-align: center; padding: 15px 0;
    font-size: 13px; font-weight: 600; color: #64748b;
    border-top: 3px solid transparent; transition: 0.2s; cursor: pointer;
  }
  .nav-item input { display: none; }
  
  .nav-item.active { color: #2563eb; border-top-color: #2563eb; background-color: #eff6ff; }
  .nav-item.active.delete-tab { color: #ef4444; border-top-color: #ef4444; background-color: #fef2f2; }

  .modal-backdrop {
    position: fixed; top: 0; left: 0; right: 0; bottom: 0;
    background: rgba(0,0,0,0.5); display: flex; align-items: center; justify-content: center; z-index: 100; padding: 20px;
  }
  .modal { background: white; padding: 24px; border-radius: 12px; width: 100%; max-width: 320px; outline: none;}
  .modal h3 { margin: 0 0 16px 0; }
  .modal input {
    width: 100%; padding: 12px; font-size: 16px; border: 2px solid #cbd5e1; border-radius: 6px; box-sizing: border-box; margin-bottom: 20px;
  }
  .modal input:focus { border-color: #2563eb; outline: none; }
  .modal-actions { display: flex; justify-content: flex-end; gap: 10px; }
  .cancel-btn { background: #f1f5f9; color: #475569; padding: 10px 16px;}
  .save-btn { background: #2563eb; color: white; padding: 10px 16px;}
</style>