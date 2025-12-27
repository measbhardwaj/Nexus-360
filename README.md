<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>NEXUS 360 | THE GHOST WEB</title>
    <style>
        /* --- DYNAMIC THEME ENGINE --- */
        :root { 
            --neon: #00f2ff; 
            --pink: #ff0050; 
            --bg: #050505; 
            --glass: rgba(255, 255, 255, 0.05);
            transition: all 0.6s cubic-bezier(0.4, 0, 0.2, 1);
        }

        * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; outline: none; }
        
        body, html { 
            margin: 0; padding: 0; width: 100%; height: 100%; 
            background: var(--bg); color: #fff; 
            font-family: 'Inter', system-ui, -apple-system, sans-serif;
            overflow: hidden;
        }

        /* --- SCREEN ARCHITECTURE --- */
        .screen {
            position: absolute; width: 100%; height: 100%;
            display: none; flex-direction: column;
            opacity: 0; transform: translateY(10px);
            transition: all 0.5s ease;
        }
        .screen.active { display: flex; opacity: 1; transform: translateY(0); }

        /* --- SEARCH PULL-DOWN --- */
        #search-gate {
            height: 0; overflow: hidden; background: rgba(0,0,0,0.8);
            border-bottom: 1px solid var(--neon); transition: 0.4s;
        }
        .search-active { height: 80px !important; }

        /* --- 3D VORTEX FEED --- */
        .vortex { flex: 1; display: flex; align-items: center; justify-content: center; perspective: 2000px; }
        .node-card {
            width: 90%; max-width: 400px; height: 500px; 
            background: var(--glass); border: 1px solid rgba(255,255,255,0.1);
            border-radius: 40px; backdrop-filter: blur(30px);
            padding: 40px; display: flex; flex-direction: column; justify-content: flex-end;
            transform: rotateX(10deg) rotateY(-5deg);
            box-shadow: 0 25px 50px rgba(0,0,0,0.5);
            cursor: pointer; transition: 0.3s;
        }
        .node-card:hover { border-color: var(--neon); box-shadow: 0 0 30px rgba(0, 242, 255, 0.2); }

        /* --- CHAT SYSTEM --- */
        .chat-flow { flex: 1; overflow-y: auto; padding: 25px; display: flex; flex-direction: column; gap: 15px; }
        .ribbon {
            padding: 15px 20px; border-radius:
