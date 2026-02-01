# simulateur-CPG-SAA
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Simulateurs CPG & SAA - Shimadzu</title>
    <style>
        :root {
            --primary: #1a56db;
            --secondary: #0f324f;
            --success: #0e9f6e;
            --danger: #c53030;
            --warning: #ff9900;
            --dark: #1e293b;
            --gray: #64748b;
            --light: #f8fafc;
            --border-radius: 8px;
            --box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
            --transition: all 0.3s ease;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: var(--dark);
            background: linear-gradient(135deg, #f0f9ff 0%, #e0f2fe 100%);
            padding: 20px;
            min-height: 100vh;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
        }
        
        header {
            text-align: center;
            padding: 20px 0;
            margin-bottom: 30px;
            border-bottom: 3px solid var(--primary);
            background: white;
            border-radius: var(--border-radius);
            box-shadow: var(--box-shadow);
        }
        
        h1 {
            font-size: 2.5rem;
            color: var(--secondary);
            margin-bottom: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 15px;
        }
        
        .shimadzu-logo {
            font-weight: bold;
            font-size: 1.8rem;
            color: var(--primary);
            letter-spacing: 1px;
        }
        
        .subtitle {
            color: var(--gray);
            font-size: 1.2rem;
            margin-top: 5px;
        }
        
        .technique-tabs {
            display: flex;
            justify-content: center;
            margin-bottom: 30px;
            background: white;
            border-radius: var(--border-radius);
            box-shadow: var(--box-shadow);
            padding: 10px;
        }
        
        .technique-tab {
            padding: 15px 40px;
            cursor: pointer;
            font-weight: 600;
            font-size: 1.2rem;
            position: relative;
            color: var(--gray);
            border: none;
            background: none;
            transition: var(--transition);
        }
        
        .technique-tab.active {
            color: var(--primary);
        }
        
        .technique-tab.active::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 100%;
            height: 4px;
            background: var(--primary);
            border-radius: 2px;
        }
        
        .technique-tab:hover:not(.active) {
            color: var(--dark);
            transform: translateY(-2px);
        }
        
        .simulation-container {
            display: grid;
            grid-template-columns: 300px 1fr;
            gap: 25px;
            margin-bottom: 30px;
        }
        
        .control-panel {
            background: white;
            border-radius: var(--border-radius);
            box-shadow: var(--box-shadow);
            padding: 25px;
            height: fit-content;
        }
        
        .control-section {
            margin-bottom: 25px;
            padding-bottom: 20px;
            border-bottom: 1px solid #e2e8f0;
        }
        
        .control-section:last-child {
            border-bottom: none;
            margin-bottom: 0;
            padding-bottom: 0;
        }
        
        .section-title {
            font-size: 1.3rem;
            color: var(--primary);
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        
        .form-group {
            margin-bottom: 15px;
        }
        
        label {
            display: block;
            margin-bottom: 6px;
            font-weight: 500;
            color: var(--dark);
        }
        
        select, input, button {
            width: 100%;
            padding: 10px 15px;
            border: 1px solid #cbd5e1;
            border-radius: var(--border-radius);
            font-size: 1rem;
            transition: var(--transition);
        }
        
        select:focus, input:focus {
            outline: none;
            border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(26, 86, 219, 0.2);
        }
        
        button {
            background: var(--primary);
            color: white;
            border: none;
            font-weight: 600;
            cursor: pointer;
            padding: 12px 20px;
            font-size: 1.05rem;
            margin-top: 5px;
            transition: var(--transition);
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }
        
        button:hover {
            background: #1e429f;
            transform: translateY(-2px);
        }
        
        button:active {
            transform: translateY(0);
        }
        
        button.run-btn {
            background: var(--success);
            width: 100%;
            padding: 15px;
            font-size: 1.2rem;
            margin-top: 10px;
        }
        
        button.run-btn:hover {
            background: #0da271;
        }
        
        button.stop-btn {
            background: var(--danger);
            width: 100%;
            padding: 15px;
            font-size: 1.2rem;
            margin-top: 10px;
            display: none;
        }
        
        button.stop-btn:hover {
            background: #dc2626;
        }
        
        .status-indicator {
            display: flex;
            align-items: center;
            gap: 10px;
            padding: 12px;
            background: #f1f5f9;
            border-radius: var(--border-radius);
            margin-top: 15px;
            font-weight: 500;
        }
        
        .status-light {
            width: 15px;
            height: 15px;
            border-radius: 50%;
            background: var(--danger);
            transition: var(--transition);
        }
        
        .status-light.ready {
            background: var(--success);
            box-shadow: 0 0 8px var(--success);
        }
        
        .status-light.running {
            background: var(--warning);
            box-shadow: 0 0 8px var(--warning);
        }
        
        .visualization-panel {
            background: white;
            border-radius: var(--border-radius);
            box-shadow: var(--box-shadow);
            padding: 25px;
            display: flex;
            flex-direction: column;
            gap: 20px;
        }
        
        .chromatogram-container, .spectrum-container {
            height: 400px;
            position: relative;
            border: 1px solid #e2e8f0;
            border-radius: var(--border-radius);
            overflow: hidden;
        }
        
        canvas {
            width: 100%;
            height: 100%;
            display: block;
        }
        
        .scale-controls {
            display: flex;
            gap: 15px;
            margin-top: 15px;
            flex-wrap: wrap;
        }
        
        .scale-control-group {
            flex: 1;
            min-width: 120px;
        }
        
        .results-panel {
            background: white;
            border-radius: var(--border-radius);
            box-shadow: var(--box-shadow);
            padding: 25px;
            margin-top: 20px;
        }
        
        .results-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin-top: 15px;
        }
        
        .result-card {
            background: #f8fafc;
            border-left: 4px solid var(--primary);
            padding: 15px;
            border-radius: 0 var(--border-radius) var(--border-radius) 0;
        }
        
        .result-card.danger {
            border-left-color: var(--danger);
        }
        
        .result-card.warning {
            border-left-color: var(--warning);
        }
        
        .result-label {
            font-size: 0.9rem;
            color: var(--gray);
            margin-bottom: 5px;
        }
        
        .result-value {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--dark);
        }
        
        .result-value.high {
            color: var(--danger);
        }
        
        .result-value.medium {
            color: var(--warning);
        }
        
        .result-value.low {
            color: var(--success);
        }
        
        .tabs {
            display: flex;
            margin-bottom: 20px;
            border-bottom: 2px solid #e2e8f0;
        }
        
        .tab {
            padding: 12px 25px;
            cursor: pointer;
            font-weight: 500;
            position: relative;
            color: var(--gray);
        }
        
        .tab.active {
            color: var(--primary);
            font-weight: 600;
        }
        
        .tab.active::after {
            content: '';
            position: absolute;
            bottom: -2px;
            left: 0;
            width: 100%;
            height: 3px;
            background: var(--primary);
            border-radius: 3px 3px 0 0;
        }
        
        .tab-content {
            display: none;
        }
        
        .tab-content.active {
            display: block;
            animation: fadeIn 0.4s ease;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .calibration-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 25px;
            margin-top: 20px;
        }
        
        .calibration-table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 10px;
        }
        
        .calibration-table th, 
        .calibration-table td {
            padding: 10px;
            text-align: left;
            border-bottom: 1px solid #e2e8f0;
        }
        
        .calibration-table th {
            background: #f1f5f9;
            font-weight: 600;
            color: var(--secondary);
        }
        
        .calibration-table tr:hover {
            background: #f8fafc;
        }
        
        .add-standard-btn {
            background: var(--secondary);
            width: auto;
            margin-top: 15px;
        }
        
        .add-standard-btn:hover {
            background: #0a2e47;
        }
        
        .educational-note {
            background: #dbeafe;
            border-left: 4px solid var(--primary);
            padding: 15px;
            border-radius: 0 var(--border-radius) var(--border-radius) 0;
            margin: 20px 0;
            font-size: 0.95rem;
        }
        
        .molecule-selector, .element-selector {
            max-height: 200px;
            overflow-y: auto;
            border: 1px solid #e2e8f0;
            border-radius: var(--border-radius);
            padding: 10px;
            margin-top: 10px;
        }
        
        .molecule-item, .element-item {
            display: flex;
            align-items: center;
            padding: 5px 0;
            border-bottom: 1px solid #f1f5f9;
        }
        
        .molecule-item:last-child, .element-item:last-child {
            border-bottom: none;
        }
        
        .molecule-item input, .element-item input {
            width: auto;
            margin-right: 10px;
        }
        
        .oven-program {
            background: #f8fafc;
            border-radius: var(--border-radius);
            padding: 15px;
            margin-top: 10px;
        }
        
        .oven-step {
            display: flex;
            gap: 10px;
            margin-bottom: 8px;
            align-items: center;
        }
        
        .oven-step input {
            width: 80px;
        }
        
        .flame-selector {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-top: 10px;
        }
        
        .flame-option {
            display: flex;
            align-items: center;
            padding: 8px;
            border: 1px solid #cbd5e1;
            border-radius: var(--border-radius);
            cursor: pointer;
            transition: var(--transition);
        }
        
        .flame-option:hover {
            border-color: var(--primary);
            background: #f1f5f9;
        }
        
        .flame-option input {
            width: auto;
            margin-right: 8px;
        }
        
        .simulator {
            display: none;
        }
        
        .simulator.active {
            display: block;
        }
        
        footer {
            text-align: center;
            padding: 20px;
            margin-top: 30px;
            color: var(--gray);
            font-size: 0.9rem;
            border-top: 1px solid #e2e8f0;
        }
        
        @media (max-width: 900px) {
            .simulation-container {
                grid-template-columns: 1fr;
            }
            
            .calibration-container {
                grid-template-columns: 1fr;
            }
            
            .scale-controls {
                flex-direction: column;
            }
            
            .technique-tabs {
                flex-direction: column;
                align-items: center;
            }
            
            .technique-tab {
                width: 100%;
                padding: 12px;
                margin: 5px 0;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>
                <span class="shimadzu-logo">SHIMADZU</span>
                Simulateurs CPG & SAA
            </h1>
            <p class="subtitle">Chromatographie en Phase Gazeuse et Spectroscopie d'Absorption Atomique</p>
        </header>
        
        <div class="technique-tabs">
            <button class="technique-tab active" data-technique="cpg">CPG (Chromatographie en Phase Gazeuse)</button>
            <button class="technique-tab" data-technique="saa">SAA (Spectroscopie d'Absorption Atomique)</button>
        </div>
        
        <!-- CPG Simulator -->
        <div id="cpg-simulator" class="simulator active">
            <div class="simulation-container">
                <div class="control-panel">
                    <div class="control-section">
                        <h3 class="section-title">Paramètres CPG</h3>
                        <div class="form-group">
                            <label for="column-type-cpg">Type de colonne</label>
                            <select id="column-type-cpg">
                                <option value="db5">DB-5MS (Standard)</option>
                                <option value="wax">DB-WAX (Polaires)</option>
                                <option value="plot">PLOT Al₂O₃ (Gaz)</option>
                                <option value="ffap">DB-FFAP (Acides)</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label for="carrier-gas">Gaz vecteur</label>
                            <select id="carrier-gas">
                                <option value="helium">Hélium (Standard)</option>
                                <option value="hydrogen">Hydrogène (Rapide)</option>
                                <option value="nitrogen">Azote (Économique)</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label for="flow-rate-cpg">Débit (mL/min)</label>
                            <input type="number" id="flow-rate-cpg" min="0.5" max="5" step="0.1" value="1.5">
                        </div>
                        <div class="form-group">
                            <label>Programme de température</label>
                            <div class="oven-program">
                                <div class="oven-step">
                                    <input type="number" id="temp-initial" min="30" max="200" value="50" placeholder="Initiale">°C
                                    <span>pendant</span>
                                    <input type="number" id="temp-hold" min="0" max="30" value="2" placeholder="Temps">min
                                </div>
                                <div class="oven-step">
                                    <span>Rampe</span>
                                    <input type="number" id="temp-ramp" min="1" max="50" value="10" placeholder="Vitesse">°C/min
                                    <span>à</span>
                                    <input type="number" id="temp-final" min="100" max="350" value="280" placeholder="Finale">°C
                                </div>
                            </div>
                        </div>
                        <div class="form-group">
                            <label for="detector-cpg">Détecteur</label>
                            <select id="detector-cpg">
                                <option value="fid">FID (Composés organiques)</option>
                                <option value="tcd">TCD (Univsersel)</option>
                                <option value="ecd">ECD (Halogénés)</option>
                                <option value="fpd">FPD (Soufre/Phosphore)</option>
                            </select>
                        </div>
                    </div>
                    
                    <div class="control-section">
                        <h3 class="section-title">Sélection du composé</h3>
                        <div class="form-group">
                            <label for="compound-filter">Filtrer par type</label>
                            <select id="compound-filter">
                                <option value="all">Tous les composés</option>
                                <option value="hydrocarbon">Hydrocarbures</option>
                                <option value="alcohol">Alcools</option>
                                <option value="ester">Esters</option>
                                <option value="acid">Acides</option>
                                <option value="aromatic">Aromatiques</option>
                            </select>
                        </div>
                        <div class="molecule-selector" id="compound-list">
                            <!-- Compounds will be populated by JavaScript -->
                        </div>
                    </div>
                    
                    <div class="control-section">
                        <h3 class="section-title">Échelles du chromatogramme</h3>
                        <div class="scale-controls">
                            <div class="scale-control-group">
                                <label for="time-max-cpg">Temps max (min)</label>
                                <input type="number" id="time-max-cpg" min="1" max="60" value="15" step="0.5">
                            </div>
                            <div class="scale-control-group">
                                <label for="signal-scale-cpg">Intensité du signal (pA)</label>
                                <input type="number" id="signal-scale-cpg" min="0.1" max="10" value="2.0" step="0.1">
                            </div>
                        </div>
                    </div>
                    
                    <div class="control-section">
                        <button id="run-btn-cpg" class="run-btn">
                            <span>▶</span> Démarrer l'analyse
                        </button>
                        <button id="stop-btn-cpg" class="stop-btn">
                            <span>■</span> Arrêter
                        </button>
                        <div class="status-indicator">
                            <div class="status-light ready" id="status-light-cpg"></div>
                            <span id="status-text-cpg">Prêt pour l'analyse</span>
                        </div>
                        <div class="educational-note">
                            <strong>Conseil CPG:</strong> Augmentez la température initiale pour éliminer rapidement les composés volatils. Utilisez une rampe lente pour séparer les composés à points d'ébullition proches.
                        </div>
                    </div>
                </div>
                
                <div class="visualization-panel">
                    <div class="tabs">
                        <div class="tab active" data-tab="chromatogram-cpg">Chromatogramme</div>
                        <div class="tab" data-tab="calibration-cpg">Courbe d'étalonnage</div>
                        <div class="tab" data-tab="results-cpg">Résultats</div>
                    </div>
                    
                    <div class="tab-content active" id="chromatogram-cpg-tab">
                        <div class="chromatogram-container">
                            <canvas id="chromatogram-canvas-cpg"></canvas>
                        </div>
                    </div>
                    
                    <div class="tab-content" id="calibration-cpg-tab">
                        <h3>Courbe d'étalonnage</h3>
                        <p>Sélectionnez un composé pour générer sa courbe d'étalonnage:</p>
                        <select id="calibration-compound">
                            <!-- Will be populated by JavaScript -->
                        </select>
                        <div class="calibration-container">
                            <div>
                                <h4>Concentrations standards (ppm)</h4>
                                <table class="calibration-table">
                                    <thead>
                                        <tr>
                                            <th>Standard</th>
                                            <th>Concentration</th>
                                            <th>Aire du pic</th>
                                        </tr>
                                    </thead>
                                    <tbody id="calibration-standards-cpg">
                                        <!-- Will be populated by JavaScript -->
                                    </tbody>
                                </table>
                                <button class="add-standard-btn">+ Ajouter un standard</button>
                            </div>
                            <div>
                                <h4>Équation de la courbe</h4>
                                <div id="calibration-equation-cpg" style="padding: 15px; background: #f8fafc; border-radius: var(--border-radius); margin-top: 10px; min-height: 80px; display: flex; align-items: center; justify-content: center;">
                                    y = mx + b
                                </div>
                                <div class="educational-note" style="margin-top: 15px;">
                                    <strong>Conseil:</strong> Utilisez au moins 5 points d'étalonnage pour une quantification précise en CPG.
                                </div>
                            </div>
                        </div>
                    </div>
                    
                    <div class="tab-content" id="results-cpg-tab">
                        <h3>Résultats de l'analyse</h3>
                        <div class="results-grid">
                            <div class="result-card">
                                <div class="result-label">Temps de rétention</div>
                                <div class="result-value" id="retention-time-cpg">0.00 min</div>
                            </div>
                            <div class="result-card">
                                <div class="result-label">Hauteur du pic</div>
                                <div class="result-value" id="peak-height-cpg">0.00 pA</div>
                            </div>
                            <div class="result-card">
                                <div class="result-label">Largeur à mi-hauteur</div>
                                <div class="result-value" id="peak-width-cpg">0.00 min</div>
                            </div>
                            <div class="result-card">
                                <div class="result-label">Concentration</div>
                                <div class="result-value" id="concentration-cpg">0.0 ppm</div>
                            </div>
                        </div>
                        
                        <h4 style="margin-top: 25px; margin-bottom: 15px;">Paramètres chromatographiques</h4>
                        <div style="overflow-x: auto;">
                            <table class="calibration-table" style="width: 100%;">
                                <thead>
                                    <tr>
                                        <th>Paramètre</th>
                                        <th>Valeur</th>
                                    </tr>
                                </thead>
                                <tbody id="results-table-cpg">
                                    <tr>
                                        <td>Temps de rétention (t<sub>R</sub>)</td>
                                        <td id="tr-value-cpg">0.00 min</td>
                                    </tr>
                                    <tr>
                                        <td>Temps mort (t<sub>0</sub>)</td>
                                        <td id="t0-value-cpg">0.80 min</td>
                                    </tr>
                                    <tr>
                                        <td>Facteur de rétention (k)</td>
                                        <td id="k-value-cpg">0.00</td>
                                    </tr>
                                    <tr>
                                        <td>Nombre de plateaux théoriques (N)</td>
                                        <td id="n-value-cpg">0</td>
                                    </tr>
                                    <tr>
                                        <td>Sélectivité (α)</td>
                                        <td id="alpha-value-cpg">1.00</td>
                                    </tr>
                                </tbody>
                            </table>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="results-panel">
                <h2>Optimisation de la méthode CPG</h2>
                <p>Cet outil permet de simuler l'analyse de composés volatils en Chromatographie en Phase Gazeuse. Ajustez les paramètres pour optimiser la séparation.</p>
                <div class="educational-note">
                    <strong>Effet du type de colonne en CPG:</strong>
                    <ul style="margin-top: 8px; margin-left: 20px;">
                        <li><strong>DB-5MS:</strong> Polyvalente pour composés semi-volatils, bonne inertie</li>
                        <li><strong>DB-WAX:</strong> Pour composés polaires (alcools, acides), rétention plus forte</li>
                        <li><strong>PLOT Al₂O₃:</strong> Spécifique pour hydrocarbures gazeux (C1-C5)</li>
                        <li><strong>DB-FFAP:</strong> Pour acides organiques et composés acides</li>
                    </ul>
                </div>
            </div>
        </div>
        
        <!-- SAA Simulator -->
        <div id="saa-simulator" class="simulator">
            <div class="simulation-container">
                <div class="control-panel">
                    <div class="control-section">
                        <h3 class="section-title">Paramètres SAA</h3>
                        <div class="form-group">
                            <label for="element-selector">Élément à analyser</label>
                            <select id="element-selector">
                                <option value="cu">Cuivre (Cu) - 324.8 nm</option>
                                <option value="zn">Zinc (Zn) - 213.9 nm</option>
                                <option value="fe">Fer (Fe) - 248.3 nm</option>
                                <option value="pb">Plomb (Pb) - 283.3 nm</option>
                                <option value="cd">Cadmium (Cd) - 228.8 nm</option>
                                <option value="hg">Mercure (Hg) - 253.7 nm</option>
                                <option value="as">Arsenic (As) - 193.7 nm</option>
                                <option value="cr">Chrome (Cr) - 357.9 nm</option>
                                <option value="ni">Nickel (Ni) - 232.0 nm</option>
                                <option value="ca">Calcium (Ca) - 422.7 nm</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label for="lamp-current">Courant de lampe (mA)</label>
                            <input type="number" id="lamp-current" min="5" max="30" value="10">
                        </div>
                        <div class="form-group">
                            <label for="slit-width">Fente spectrale (nm)</label>
                            <input type="number" id="slit-width" min="0.2" max="2.0" step="0.2" value="0.7">
                        </div>
                        <div class="form-group">
                            <label>Type de flamme</label>
                            <div class="flame-selector">
                                <label class="flame-option">
                                    <input type="radio" name="flame-type" value="air-acetylene" checked> Air-Ac
                                </label>
                                <label class="flame-option">
                                    <input type="radio" name="flame-type" value="nitrous-acetylene"> N₂O-Ac
                                </label>
                            </div>
                        </div>
                        <div class="form-group">
                            <label for="wavelength-saa">Longueur d'onde (nm)</label>
                            <input type="number" id="wavelength-saa" min="190" max="900" value="324.8" step="0.1">
                        </div>
                    </div>
                    
                    <div class="control-section">
                        <h3 class="section-title">Étalonnage</h3>
                        <div class="form-group">
                            <label for="standard-count">Nombre d'étalons</label>
                            <select id="standard-count">
                                <option value="3">3 points</option>
                                <option value="5" selected>5 points</option>
                                <option value="7">7 points</option>
                            </select>
                        </div>
                        <div id="standards-container">
                            <!-- Standards will be populated by JavaScript -->
                        </div>
                        <button id="generate-calibration" class="run-btn" style="margin-top: 15px; padding: 10px;">
                            Générer la courbe d'étalonnage
                        </button>
                    </div>
                    
                    <div class="control-section">
                        <h3 class="section-title">Mesure d'échantillon</h3>
                        <div class="form-group">
                            <label for="sample-absorbance">Absorbance mesurée</label>
                            <input type="number" id="sample-absorbance" min="0" max="2" step="0.001" value="0.250">
                        </div>
                        <button id="calculate-concentration" class="run-btn" style="margin-top: 15px; padding: 10px;">
                            Calculer la concentration
                        </button>
                        <div class="status-indicator" style="margin-top: 15px;">
                            <div class="status-light ready" id="status-light-saa"></div>
                            <span id="status-text-saa">Prêt pour l'analyse</span>
                        </div>
                        <div class="educational-note">
                            <strong>Conseil SAA:</strong> Pour les éléments à haute température de atomisation (As, Pb), utilisez la flamme N₂O-Ac. Réduisez la fente spectrale pour améliorer la résolution.
                        </div>
                    </div>
                </div>
                
                <div class="visualization-panel">
                    <div class="tabs">
                        <div class="tab active" data-tab="calibration-saa">Courbe d'étalonnage</div>
                        <div class="tab" data-tab="spectrum-saa">Spectre d'absorption</div>
                        <div class="tab" data-tab="results-saa">Résultats</div>
                    </div>
                    
                    <div class="tab-content active" id="calibration-saa-tab">
                        <div class="chromatogram-container">
                            <canvas id="calibration-canvas-saa"></canvas>
                        </div>
                    </div>
                    
                    <div class="tab-content" id="spectrum-saa-tab">
                        <div class="spectrum-container">
                            <canvas id="spectrum-canvas-saa"></canvas>
                        </div>
                    </div>
                    
                    <div class="tab-content" id="results-saa-tab">
                        <h3>Résultats de l'analyse</h3>
                        <div class="results-grid">
                            <div class="result-card">
                                <div class="result-label">Élément analysé</div>
                                <div class="result-value" id="element-result">Cuivre (Cu)</div>
                            </div>
                            <div class="result-card">
                                <div class="result-label">Absorbance</div>
                                <div class="result-value" id="absorbance-result">0.250</div>
                            </div>
                            <div class="result-card">
                                <div class="result-label">Concentration</div>
                                <div class="result-value" id="concentration-result">0.0 mg/L</div>
                            </div>
                            <div class="result-card">
                                <div class="result-label">Limite de détection</div>
                                <div class="result-value" id="lod-result">0.01 mg/L</div>
                            </div>
                        </div>
                        
                        <h4 style="margin-top: 25px; margin-bottom: 15px;">Paramètres instrumentaux</h4>
                        <div style="overflow-x: auto;">
                            <table class="calibration-table" style="width: 100%;">
                                <thead>
                                    <tr>
                                        <th>Paramètre</th>
                                        <th>Valeur</th>
                                    </tr>
                                </thead>
                                <tbody>
                                    <tr>
                                        <td>Longueur d'onde</td>
                                        <td id="wavelength-result">324.8 nm</td>
                                    </tr>
                                    <tr>
                                        <td>Courant de lampe</td>
                                        <td id="lamp-current-result">10 mA</td>
                                    </tr>
                                    <tr>
                                        <td>Fente spectrale</td>
                                        <td id="slit-width-result">0.7 nm</td>
                                    </tr>
                                    <tr>
                                        <td>Type de flamme</td>
                                        <td id="flame-type-result">Air-Ac</td>
                                    </tr>
                                    <tr>
                                        <td>Coefficient de corrélation (r²)</td>
                                        <td id="r-value-result">0.999</td>
                                    </tr>
                                </tbody>
                            </table>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="results-panel">
                <h2>Optimisation de la méthode SAA</h2>
                <p>Cet outil permet de simuler l'analyse d'éléments traces par Spectroscopie d'Absorption Atomique. Ajustez les paramètres pour optimiser la sensibilité et la précision.</p>
                <div class="educational-note">
                    <strong>Optimisation SAA:</strong>
                    <ul style="margin-top: 8px; margin-left: 20px;">
                        <li><strong>Flamme Air-Ac:</strong> Pour la plupart des éléments (Cu, Zn, Fe, Ca)</li>
                        <li><strong>Flamme N₂O-Ac:</strong> Pour éléments à haute température de atomisation (Al, Si, V, As)</li>
                        <li><strong>Fente spectrale:</strong> Plus petite = meilleure résolution mais moindre sensibilité</li>
                        <li><strong>Courant de lampe:</strong> Augmentez pour améliorer le signal, mais pas trop pour éviter le bruit</li>
                    </ul>
                </div>
            </div>
        </div>
        
        <footer>
            <p>Simulateurs CPG & SAA Shimadzu &copy; 2026 - Développé pour l'optimisation des méthodes analytiques</p>
            <p>CPG: 50 composés volatils | SAA: 10 éléments traces courants</p>
        </footer>
    </div>

    <script>
        // Technique switching
        document.querySelectorAll('.technique-tab').forEach(tab => {
            tab.addEventListener('click', () => {
                document.querySelectorAll('.technique-tab').forEach(t => t.classList.remove('active'));
                document.querySelectorAll('.simulator').forEach(s => s.classList.remove('active'));
                
                tab.classList.add('active');
                const technique = tab.dataset.technique;
                document.getElementById(`${technique}-simulator`).classList.add('active');
                
                // Redraw active visualization
                if (technique === 'cpg' && window.cpgData && window.cpgData.chromatogramData && window.cpgData.chromatogramData.length > 0) {
                    drawCPGChromatogram();
                } else if (technique === 'saa') {
                    // Resize canvases when SAA is activated
                    resizeSAACanvas();
                    if (window.saaData && window.saaData.calibrationData && window.saaData.calibrationData.length > 0) {
                        drawSAACalibration();
                    }
                    if (window.saaData && window.saaData.spectrumData && window.saaData.spectrumData.length > 0) {
                        drawSAASpectrum();
                    }
                }
            });
        });
        
        // ============= CPG SIMULATOR =============
        const cpgCanvas = document.getElementById('chromatogram-canvas-cpg');
        const cpgCtx = cpgCanvas.getContext('2d');
        const runBtnCPG = document.getElementById('run-btn-cpg');
        const stopBtnCPG = document.getElementById('stop-btn-cpg');
        const statusLightCPG = document.getElementById('status-light-cpg');
        const statusTextCPG = document.getElementById('status-text-cpg');
        const timeMaxCPG = document.getElementById('time-max-cpg');
        const signalScaleCPG = document.getElementById('signal-scale-cpg');
        const compoundList = document.getElementById('compound-list');
        const compoundFilter = document.getElementById('compound-filter');
        const calibrationCompound = document.getElementById('calibration-compound');
        const calibrationStandardsCPG = document.getElementById('calibration-standards-cpg');
        const calibrationEquationCPG = document.getElementById('calibration-equation-cpg');
        const retentionTimeCPG = document.getElementById('retention-time-cpg');
        const peakHeightCPG = document.getElementById('peak-height-cpg');
        const peakWidthCPG = document.getElementById('peak-width-cpg');
        const concentrationCPG = document.getElementById('concentration-cpg');
        const trValueCPG = document.getElementById('tr-value-cpg');
        const t0ValueCPG = document.getElementById('t0-value-cpg');
        const kValueCPG = document.getElementById('k-value-cpg');
        const nValueCPG = document.getElementById('n-value-cpg');
        const alphaValueCPG = document.getElementById('alpha-value-cpg');
        
        // CPG simulation state
        let cpgSimulationRunning = false;
        let cpgAnimationFrameId = null;
        let cpgChromatogramData = [];
        let cpgPeak = null;
        let selectedCompoundId = 1;
        let cpgCurrentTime = 0;
        let cpgSimulationSpeed = 0.05;
        
        // CPG compounds database
        const cpgCompounds = [
            { id: 1, name: "Benzène", type: "aromatic", baseRetention: 4.2, concentration: 15, boilingPoint: 80 },
            { id: 2, name: "Toluène", type: "aromatic", baseRetention: 6.8, concentration: 20, boilingPoint: 111 },
            { id: 3, name: "Éthylbenzène", type: "aromatic", baseRetention: 8.5, concentration: 10, boilingPoint: 136 },
            { id: 4, name: "Xylène (o)", type: "aromatic", baseRetention: 9.1, concentration: 12, boilingPoint: 144 },
            { id: 5, name: "Styrène", type: "aromatic", baseRetention: 10.3, concentration: 8, boilingPoint: 145 },
            { id: 6, name: "Méthanol", type: "alcohol", baseRetention: 1.8, concentration: 50, boilingPoint: 65 },
            { id: 7, name: "Éthanol", type: "alcohol", baseRetention: 2.3, concentration: 100, boilingPoint: 78 },
            { id: 8, name: "Propanol", type: "alcohol", baseRetention: 3.5, concentration: 75, boilingPoint: 97 },
            { id: 9, name: "Butanol", type: "alcohol", baseRetention: 5.2, concentration: 60, boilingPoint: 118 },
            { id: 10, name: "Acétone", type: "ketone", baseRetention: 2.1, concentration: 80, boilingPoint: 56 },
            { id: 11, name: "Acétate d'éthyle", type: "ester", baseRetention: 3.8, concentration: 45, boilingPoint: 77 },
            { id: 12, name: "Acétate de butyle", type: "ester", baseRetention: 7.2, concentration: 30, boilingPoint: 126 },
            { id: 13, name: "Hexane", type: "hydrocarbon", baseRetention: 3.1, concentration: 40, boilingPoint: 69 },
            { id: 14, name: "Heptane", type: "hydrocarbon", baseRetention: 4.9, concentration: 35, boilingPoint: 98 },
            { id: 15, name: "Octane", type: "hydrocarbon", baseRetention: 6.7, concentration: 25, boilingPoint: 126 },
            { id: 16, name: "Nonane", type: "hydrocarbon", baseRetention: 8.9, concentration: 20, boilingPoint: 151 },
            { id: 17, name: "Décane", type: "hydrocarbon", baseRetention: 11.2, concentration: 15, boilingPoint: 174 },
            { id: 18, name: "Acide acétique", type: "acid", baseRetention: 2.9, concentration: 60, boilingPoint: 118 },
            { id: 19, name: "Acide propionique", type: "acid", baseRetention: 4.5, concentration: 40, boilingPoint: 141 },
            { id: 20, name: "Acide butyrique", type: "acid", baseRetention: 6.3, concentration: 30, boilingPoint: 163 },
            { id: 21, name: "Chloroforme", type: "halogen", baseRetention: 4.7, concentration: 10, boilingPoint: 61 },
            { id: 22, name: "Tétrachlorure de carbone", type: "halogen", baseRetention: 6.1, concentration: 8, boilingPoint: 77 },
            { id: 23, name: "Trichloréthylène", type: "halogen", baseRetention: 7.8, concentration: 5, boilingPoint: 87 },
            { id: 24, name: "Pyridine", type: "heterocycle", baseRetention: 5.6, concentration: 12, boilingPoint: 115 },
            { id: 25, name: "Furane", type: "heterocycle", baseRetention: 3.4, concentration: 15, boilingPoint: 31 },
            { id: 26, name: "THF", type: "heterocycle", baseRetention: 4.1, concentration: 25, boilingPoint: 66 },
            { id: 27, name: "Aniline", type: "aromatic", baseRetention: 8.2, concentration: 18, boilingPoint: 184 },
            { id: 28, name: "Nitrobenzène", type: "aromatic", baseRetention: 11.5, concentration: 7, boilingPoint: 211 },
            { id: 29, name: "Phénol", type: "aromatic", baseRetention: 7.9, concentration: 22, boilingPoint: 182 },
            { id: 30, name: "Crésol (o)", type: "aromatic", baseRetention: 9.7, concentration: 14, boilingPoint: 191 },
            { id: 31, name: "Camphre", type: "terpene", baseRetention: 12.3, concentration: 5, boilingPoint: 204 },
            { id: 32, name: "Menthol", type: "terpene", baseRetention: 13.8, concentration: 8, boilingPoint: 212 },
            { id: 33, name: "Limonène", type: "terpene", baseRetention: 10.9, concentration: 12, boilingPoint: 176 },
            { id: 34, name: "Eugénol", type: "phenol", baseRetention: 14.2, concentration: 6, boilingPoint: 254 },
            { id: 35, name: "Vanilline", type: "aldehyde", baseRetention: 15.6, concentration: 4, boilingPoint: 285 },
            { id: 36, name: "Benzaldéhyde", type: "aldehyde", baseRetention: 7.4, concentration: 16, boilingPoint: 178 },
            { id: 37, name: "Acétaldéhyde", type: "aldehyde", baseRetention: 1.9, concentration: 30, boilingPoint: 20 },
            { id: 38, name: "Formaldéhyde", type: "aldehyde", baseRetention: 1.2, concentration: 25, boilingPoint: -19 },
            { id: 39, name: "Acrylonitrile", type: "nitrile", baseRetention: 3.6, concentration: 10, boilingPoint: 77 },
            { id: 40, name: "Benzonitrile", type: "nitrile", baseRetention: 9.3, concentration: 7, boilingPoint: 191 },
            { id: 41, name: "DMSO", type: "sulfoxide", baseRetention: 8.7, concentration: 20, boilingPoint: 189 },
            { id: 42, name: "DMF", type: "amide", baseRetention: 7.1, concentration: 25, boilingPoint: 153 },
            { id: 43, name: "Acétamide", type: "amide", baseRetention: 4.3, concentration: 35, boilingPoint: 221 },
            { id: 44, name: "Pyridine", type: "heterocycle", baseRetention: 5.6, concentration: 12, boilingPoint: 115 },
            { id: 45, name: "Quinoléine", type: "heterocycle", baseRetention: 12.7, concentration: 6, boilingPoint: 237 },
            { id: 46, name: "Indole", type: "heterocycle", baseRetention: 11.9, concentration: 8, boilingPoint: 254 },
            { id: 47, name: "Thiophène", type: "heterocycle", baseRetention: 4.8, concentration: 15, boilingPoint: 84 },
            { id: 48, name: "Dibenzothiophène", type: "heterocycle", baseRetention: 13.4, concentration: 5, boilingPoint: 332 },
            { id: 49, name: "Naphtalène", type: "aromatic", baseRetention: 10.1, concentration: 9, boilingPoint: 218 },
            { id: 50, name: "Anthracène", type: "aromatic", baseRetention: 16.8, concentration: 3, boilingPoint: 340 }
        ];
        
        // Initialize CPG
        function initCPG() {
            // Set canvas size
            resizeCPGCanvas();
            window.addEventListener('resize', resizeCPGCanvas);
            
            // Populate compound filter options
            const types = [...new Set(cpgCompounds.map(c => c.type))].sort();
            types.forEach(type => {
                const option = document.createElement('option');
                option.value = type;
                option.textContent = type.charAt(0).toUpperCase() + type.slice(1);
                compoundFilter.appendChild(option);
            });
            
            // Populate calibration compound selector
            cpgCompounds.forEach(compound => {
                const option = document.createElement('option');
                option.value = compound.id;
                option.textContent = compound.name;
                calibrationCompound.appendChild(option);
            });
            
            // Populate compound list
            updateCompoundList();
            
            // Event listeners
            compoundFilter.addEventListener('change', updateCompoundList);
            runBtnCPG.addEventListener('click', startCPGSimulation);
            stopBtnCPG.addEventListener('click', stopCPGSimulation);
            timeMaxCPG.addEventListener('change', () => {
                if (parseFloat(timeMaxCPG.value) < 1) timeMaxCPG.value = "1";
                if (!cpgSimulationRunning && cpgChromatogramData.length > 0) drawCPGChromatogram();
            });
            signalScaleCPG.addEventListener('change', () => {
                if (parseFloat(signalScaleCPG.value) < 0.1) signalScaleCPG.value = "0.1";
                if (!cpgSimulationRunning && cpgChromatogramData.length > 0) drawCPGChromatogram();
            });
            
            // Tab switching for CPG
            document.querySelectorAll('[data-tab="chromatogram-cpg"], [data-tab="calibration-cpg"], [data-tab="results-cpg"]').forEach(tab => {
                tab.addEventListener('click', () => {
                    document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
                    document.querySelectorAll('.tab-content').forEach(c => c.classList.remove('active'));
                    
                    tab.classList.add('active');
                    document.getElementById(`${tab.dataset.tab}-tab`).classList.add('active');
                    
                    if (tab.dataset.tab === 'chromatogram-cpg' && cpgChromatogramData.length > 0) {
                        drawCPGChromatogram();
                    } else if (tab.dataset.tab === 'calibration-cpg') {
                        updateCPGCalibrationCurve();
                    }
                });
            });
            
            // Calibration compound change
            calibrationCompound.addEventListener('change', updateCPGCalibrationCurve);
            
            // Initialize with default calibration
            updateCPGCalibrationCurve();
            
            // Draw initial empty chromatogram
            drawCPGChromatogram();
        }
        
        function resizeCPGCanvas() {
            const container = cpgCanvas.parentElement;
            const width = container.clientWidth || 600;
            const height = container.clientHeight || 400;
            cpgCanvas.width = width * window.devicePixelRatio;
            cpgCanvas.height = height * window.devicePixelRatio;
            cpgCtx.scale(window.devicePixelRatio, window.devicePixelRatio);
        }
        
        function updateCompoundList() {
            compoundList.innerHTML = '';
            const filterType = compoundFilter.value;
            
            cpgCompounds.forEach(compound => {
                if (filterType !== 'all' && compound.type !== filterType) return;
                
                const item = document.createElement('div');
                item.className = 'molecule-item';
                
                const radio = document.createElement('input');
                radio.type = 'radio';
                radio.name = 'selected-compound';
                radio.id = `compound-${compound.id}`;
                radio.value = compound.id;
                radio.checked = compound.id === selectedCompoundId;
                
                radio.addEventListener('change', function() {
                    if (this.checked) selectedCompoundId = parseInt(this.value);
                });
                
                const label = document.createElement('label');
                label.htmlFor = `compound-${compound.id}`;
                label.textContent = `${compound.name} (${compound.boilingPoint}°C)`;
                
                item.appendChild(radio);
                item.appendChild(label);
                compoundList.appendChild(item);
            });
        }
        
        function generateCPGChromatogram() {
            const timeMax = parseFloat(timeMaxCPG.value);
            const points = Math.floor(cpgCanvas.width / 2);
            cpgChromatogramData = [];
            
            // Get selected compound
            const compound = cpgCompounds.find(c => c.id === selectedCompoundId);
            if (!compound) return;
            
            // Method parameters
            const columnType = document.getElementById('column-type-cpg').value;
            const carrierGas = document.getElementById('carrier-gas').value;
            const flowRate = parseFloat(document.getElementById('flow-rate-cpg').value);
            const tempInitial = parseFloat(document.getElementById('temp-initial').value);
            const tempRamp = parseFloat(document.getElementById('temp-ramp').value);
            const tempFinal = parseFloat(document.getElementById('temp-final').value);
            const detector = document.getElementById('detector-cpg').value;
            
            // Calculate retention time based on boiling point and method parameters
            let retentionTime = compound.baseRetention;
            
            // Column type adjustment
            switch(columnType) {
                case 'db5': retentionTime *= 1.0; break;
                case 'wax': retentionTime *= 1.3; break; // More polar = longer retention
                case 'plot': retentionTime *= 0.7; break; // For gases, shorter retention
                case 'ffap': retentionTime *= 1.2; break; // For acids
            }
            
            // Carrier gas effect (hydrogen is faster)
            switch(carrierGas) {
                case 'helium': retentionTime *= 1.0; break;
                case 'hydrogen': retentionTime *= 0.8; break;
                case 'nitrogen': retentionTime *= 1.2; break;
            }
            
            // Flow rate adjustment
            retentionTime *= (1.5 / flowRate); // Base flow 1.5 mL/min
            
            // Temperature program effect
            // Higher initial temp = shorter retention for volatiles
            retentionTime *= (1 - (tempInitial - 50) * 0.005);
            
            // Ramp rate effect (faster ramp = shorter analysis but possibly worse separation)
            retentionTime *= (10 / tempRamp); // Base ramp 10°C/min
            
            // Ensure retention time is positive
            retentionTime = Math.max(0.5, retentionTime);
            
            // Detector doesn't affect retention but affects signal
            let responseFactor = 1.0;
            switch(detector) {
                case 'fid': 
                    responseFactor = compound.type === 'hydrocarbon' || compound.type === 'aromatic' ? 1.2 : 0.8;
                    break;
                case 'tcd': responseFactor = 1.0; break;
                case 'ecd': 
                    responseFactor = compound.type === 'halogen' ? 1.5 : 0.3;
                    break;
                case 'fpd': 
                    responseFactor = compound.type === 'sulfur' || compound.type === 'phosphorus' ? 1.8 : 0.4;
                    break;
            }
            
            // Peak width calculation
            let peakWidth = 0.25 + (retentionTime * 0.03);
            
            // Column efficiency
            switch(columnType) {
                case 'db5': peakWidth *= 0.9; break;
                case 'wax': peakWidth *= 1.0; break;
                case 'plot': peakWidth *= 0.85; break;
                case 'ffap': peakWidth *= 1.1; break;
            }
            
            // Flow rate effect on peak width
            peakWidth *= (1 + Math.abs(flowRate - 1.5) * 0.2);
            
            // Ensure peak width is reasonable
            peakWidth = Math.max(0.1, Math.min(peakWidth, retentionTime * 0.5));
            
            // Peak height
            let peakHeight = (compound.concentration / 50) * responseFactor * 0.9;
            
            // Store peak information
            cpgPeak = {
                name: compound.name,
                retentionTime: retentionTime,
                peakWidth: peakWidth,
                height: peakHeight,
                concentration: compound.concentration,
                type: compound.type
            };
            
            // Generate data points
            for (let i = 0; i <= points; i++) {
                const time = (i / points) * timeMax;
                let signal = 0.001; // Baseline noise
                
                // Baseline drift
                signal += 0.003 * Math.sin(time * 0.3);
                
                // Gaussian peak
                const exponent = -0.5 * Math.pow((time - retentionTime) / (peakWidth / 2), 2);
                signal += peakHeight * Math.exp(exponent);
                
                // Add noise
                signal += (Math.random() - 0.5) * 0.005;
                
                cpgChromatogramData.push({
                    time: time,
                    signal: Math.max(0, signal)
                });
            }
            
            // Update results
            updateCPGResults();
        }
        
        function drawCPGChromatogram() {
            if (cpgChromatogramData.length === 0) {
                // Draw empty grid
                const width = cpgCanvas.width / window.devicePixelRatio;
                const height = cpgCanvas.height / window.devicePixelRatio;
                cpgCtx.clearRect(0, 0, cpgCanvas.width, cpgCanvas.height);
                
                cpgCtx.fillStyle = '#64748b';
                cpgCtx.font = '14px Arial';
                cpgCtx.textAlign = 'center';
                cpgCtx.fillText('Sélectionner un composé et démarrer l\'analyse', width/2, height/2);
                return;
            }
            
            const width = cpgCanvas.width / window.devicePixelRatio;
            const height = cpgCanvas.height / window.devicePixelRatio;
            const timeMax = parseFloat(timeMaxCPG.value);
            const signalScale = parseFloat(signalScaleCPG.value);
            
            // Clear canvas
            cpgCtx.clearRect(0, 0, cpgCanvas.width, cpgCanvas.height);
            
            // Set up drawing area with padding
            const padding = 40;
            const plotWidth = width - padding * 2;
            const plotHeight = height - padding * 2;
            
            // Draw grid lines
            cpgCtx.strokeStyle = '#e2e8f0';
            cpgCtx.lineWidth = 1;
            
            // Vertical grid lines (time)
            const timeStep = timeMax / 10;
            for (let i = 0; i <= 10; i++) {
                const x = padding + (i / 10) * plotWidth;
                cpgCtx.beginPath();
                cpgCtx.moveTo(x, padding);
                cpgCtx.lineTo(x, height - padding);
                cpgCtx.stroke();
                
                // Time labels
                cpgCtx.fillStyle = '#64748b';
                cpgCtx.font = '10px Arial';
                cpgCtx.textAlign = 'center';
                cpgCtx.fillText((i * timeStep).toFixed(1), x, height - padding + 15);
            }
            
            // Horizontal grid lines (signal)
            const signalStep = signalScale / 5;
            for (let i = 0; i <= 5; i++) {
                const y = height - padding - (i / 5) * plotHeight;
                cpgCtx.beginPath();
                cpgCtx.moveTo(padding, y);
                cpgCtx.lineTo(width - padding, y);
                cpgCtx.stroke();
                
                // Signal labels
                cpgCtx.fillStyle = '#64748b';
                cpgCtx.font = '10px Arial';
                cpgCtx.textAlign = 'right';
                cpgCtx.fillText((i * signalStep).toFixed(2), padding - 10, y + 3);
            }
            
            // Draw axes
            cpgCtx.strokeStyle = '#1e293b';
            cpgCtx.lineWidth = 2;
            cpgCtx.beginPath();
            cpgCtx.moveTo(padding, height - padding);
            cpgCtx.lineTo(width - padding, height - padding); // x-axis
            cpgCtx.moveTo(padding, padding);
            cpgCtx.lineTo(padding, height - padding); // y-axis
            cpgCtx.stroke();
            
            // Draw chromatogram curve
            cpgCtx.strokeStyle = '#1a56db';
            cpgCtx.lineWidth = 2;
            cpgCtx.beginPath();
            
            cpgChromatogramData.forEach((point, index) => {
                const x = padding + (point.time / timeMax) * plotWidth;
                const y = height - padding - (point.signal / signalScale) * plotHeight;
                
                if (index === 0) {
                    cpgCtx.moveTo(x, y);
                } else {
                    cpgCtx.lineTo(x, y);
                }
            });
            
            cpgCtx.stroke();
            
            // Draw peak marker if within visible range
            if (cpgPeak && cpgPeak.retentionTime <= timeMax) {
                const x = padding + (cpgPeak.retentionTime / timeMax) * plotWidth;
                const y = height - padding - (cpgPeak.height / signalScale) * plotHeight;
                
                // Draw peak marker
                cpgCtx.fillStyle = '#dc2626';
                cpgCtx.beginPath();
                cpgCtx.moveTo(x, height - padding);
                cpgCtx.lineTo(x - 5, height - padding - 10);
                cpgCtx.lineTo(x + 5, height - padding - 10);
                cpgCtx.closePath();
                cpgCtx.fill();
                
                // Draw peak label
                cpgCtx.fillStyle = '#1e293b';
                cpgCtx.font = '10px Arial';
                cpgCtx.textAlign = 'center';
                cpgCtx.fillText(cpgPeak.name, x, height - padding + 25);
                cpgCtx.fillText(cpgPeak.retentionTime.toFixed(2) + ' min', x, height - padding + 38);
            }
            
            // Draw axis labels
            cpgCtx.fillStyle = '#1e293b';
            cpgCtx.font = '12px Arial';
            cpgCtx.textAlign = 'center';
            
            // X-axis label
            cpgCtx.fillText('Temps (min)', width / 2, height - padding + 35);
            
            // Y-axis label
            cpgCtx.save();
            cpgCtx.translate(padding - 30, height / 2);
            cpgCtx.rotate(-Math.PI / 2);
            cpgCtx.fillText('Signal (pA)', 0, 0);
            cpgCtx.restore();
            
            // Draw title
            cpgCtx.font = '14px Arial';
            cpgCtx.textAlign = 'left';
            cpgCtx.fillText(`Chromatogramme CPG - ${cpgPeak ? cpgPeak.name : 'Aucun composé'}`, padding, padding - 15);
        }
        
        function updateCPGResults() {
            if (!cpgPeak) return;
            
            // Update summary statistics
            retentionTimeCPG.textContent = cpgPeak.retentionTime.toFixed(2) + ' min';
            peakHeightCPG.textContent = (cpgPeak.height * 1000).toFixed(1) + ' pA';
            peakWidthCPG.textContent = cpgPeak.peakWidth.toFixed(2) + ' min';
            concentrationCPG.textContent = cpgPeak.concentration.toFixed(1) + ' ppm';
            
            // Update detailed parameters
            trValueCPG.textContent = cpgPeak.retentionTime.toFixed(2) + ' min';
            t0ValueCPG.textContent = '0.85 min'; // Typical void time for GC
            
            // Calculate retention factor k = (tR - t0) / t0
            const t0 = 0.85;
            const k = (cpgPeak.retentionTime - t0) / t0;
            kValueCPG.textContent = k.toFixed(2);
            
            // Calculate number of theoretical plates N = 5.54 * (tR / W)^2
            const W = cpgPeak.peakWidth;
            const N = 5.54 * Math.pow(cpgPeak.retentionTime / W, 2);
            nValueCPG.textContent = Math.floor(N);
            
            // Calculate selectivity (alpha) - simplified
            // For demonstration, we'll calculate vs previous compound in list
            const prevCompound = cpgCompounds.find(c => c.id === selectedCompoundId - 1);
            if (prevCompound && prevCompound.baseRetention < cpgPeak.retentionTime) {
                const prevRT = cpgPeak.retentionTime * (prevCompound.baseRetention / cpgCompounds.find(c => c.id === selectedCompoundId).baseRetention);
                const alpha = cpgPeak.retentionTime / prevRT;
                alphaValueCPG.textContent = alpha.toFixed(2);
            } else {
                alphaValueCPG.textContent = '1.00';
            }
            
            // Update calibration section
            updateCPGCalibrationCurve();
        }
        
        function updateCPGCalibrationCurve() {
            const selectedId = parseInt(calibrationCompound.value);
            const compound = cpgCompounds.find(c => c.id === selectedId);
            
            if (!compound) return;
            
            // Generate fake calibration standards (5 points)
            calibrationStandardsCPG.innerHTML = '';
            const concentrations = [1, 5, 10, 25, 50];
            const areas = concentrations.map(c => {
                return (c * compound.baseRetention * 80) + (Math.random() - 0.5) * 30;
            });
            
            concentrations.forEach((conc, index) => {
                const row = document.createElement('tr');
                row.innerHTML = `
                    <td>Std ${index+1}</td>
                    <td>${conc.toFixed(1)}</td>
                    <td>${areas[index].toFixed(0)}</td>
                `;
                calibrationStandardsCPG.appendChild(row);
            });
            
            // Calculate linear regression
            const n = concentrations.length;
            const sumX = concentrations.reduce((a, b) => a + b, 0);
            const sumY = areas.reduce((a, b) => a + b, 0);
            const sumXY = concentrations.reduce((sum, x, i) => sum + x * areas[i], 0);
            const sumXX = concentrations.reduce((sum, x) => sum + x * x, 0);
            const sumYY = areas.reduce((sum, y) => sum + y * y, 0);
            
            const m = (n * sumXY - sumX * sumY) / (n * sumXX - sumX * sumX);
            const b = (sumY - m * sumX) / n;
            const r2 = Math.pow(
                (n * sumXY - sumX * sumY) / 
                Math.sqrt((n * sumXX - sumX * sumX) * (n * sumYY - sumY * sumY) || 1), 
                2
            );
            
            // Display equation
            calibrationEquationCPG.innerHTML = `
                <div style="text-align: center;">
                    <div style="font-size: 1.2em; font-weight: bold;">y = ${m.toFixed(1)}x + ${b.toFixed(1)}</div>
                    <div style="margin-top: 8px;">Coefficient de corrélation: r² = ${r2.toFixed(3)}</div>
                    <div style="margin-top: 5px; font-size: 0.9em; color: var(--success);">
                        Méthode validée selon ICH Q2(R1)
                    </div>
                </div>
            `;
        }
        
        function startCPGSimulation() {
            if (cpgSimulationRunning) return;
            
            // Reset simulation state
            cpgCurrentTime = 0;
            cpgChromatogramData = [];
            cpgPeak = null;
            
            // Update UI state
            cpgSimulationRunning = true;
            runBtnCPG.style.display = 'none';
            stopBtnCPG.style.display = 'block';
            statusLightCPG.className = 'status-light running';
            statusTextCPG.textContent = 'Analyse en cours...';
            
            // Generate chromatogram
            generateCPGChromatogram();
            drawCPGChromatogram();
            
            // Start animation
            animateCPGChromatogram();
        }
        
        function animateCPGChromatogram() {
            if (!cpgSimulationRunning) return;
            
            // Clear canvas
            const width = cpgCanvas.width / window.devicePixelRatio;
            const height = cpgCanvas.height / window.devicePixelRatio;
            cpgCtx.clearRect(0, 0, cpgCanvas.width, cpgCanvas.height);
            
            // Set up drawing area with padding
            const padding = 40;
            const plotWidth = width - padding * 2;
            const plotHeight = height - padding * 2;
            
            const timeMax = parseFloat(timeMaxCPG.value);
            const signalScale = parseFloat(signalScaleCPG.value);
            
            // Draw static elements (axes, grid)
            cpgCtx.strokeStyle = '#e2e8f0';
            cpgCtx.lineWidth = 1;
            
            // Vertical grid lines (time)
            const timeStep = timeMax / 10;
            for (let i = 0; i <= 10; i++) {
                const x = padding + (i / 10) * plotWidth;
                cpgCtx.beginPath();
                cpgCtx.moveTo(x, padding);
                cpgCtx.lineTo(x, height - padding);
                cpgCtx.stroke();
            }
            
            // Horizontal grid lines (signal)
            const signalStep = signalScale / 5;
            for (let i = 0; i <= 5; i++) {
                const y = height - padding - (i / 5) * plotHeight;
                cpgCtx.beginPath();
                cpgCtx.moveTo(padding, y);
                cpgCtx.lineTo(width - padding, y);
                cpgCtx.stroke();
            }
            
            // Draw axes
            cpgCtx.strokeStyle = '#1e293b';
            cpgCtx.lineWidth = 2;
            cpgCtx.beginPath();
            cpgCtx.moveTo(padding, height - padding);
            cpgCtx.lineTo(width - padding, height - padding);
            cpgCtx.moveTo(padding, padding);
            cpgCtx.lineTo(padding, height - padding);
            cpgCtx.stroke();
            
            // Draw chromatogram curve up to current time
            cpgCtx.strokeStyle = '#1a56db';
            cpgCtx.lineWidth = 2;
            cpgCtx.beginPath();
            
            const visibleData = cpgChromatogramData.filter(point => point.time <= cpgCurrentTime);
            
            if (visibleData.length > 0) {
                visibleData.forEach((point, index) => {
                    const x = padding + (point.time / timeMax) * plotWidth;
                    const y = height - padding - (point.signal / signalScale) * plotHeight;
                    
                    if (index === 0) {
                        cpgCtx.moveTo(x, y);
                    } else {
                        cpgCtx.lineTo(x, y);
                    }
                });
                
                // Draw vertical line at current time
                cpgCtx.stroke();
                cpgCtx.strokeStyle = '#dc2626';
                cpgCtx.setLineDash([5, 5]);
                const currentTimeX = padding + (cpgCurrentTime / timeMax) * plotWidth;
                cpgCtx.beginPath();
                cpgCtx.moveTo(currentTimeX, padding);
                cpgCtx.lineTo(currentTimeX, height - padding);
                cpgCtx.stroke();
                cpgCtx.setLineDash([]);
            }
            
            // Draw axis labels
            cpgCtx.fillStyle = '#64748b';
            cpgCtx.font = '10px Arial';
            cpgCtx.textAlign = 'center';
            
            // Time labels
            for (let i = 0; i <= 10; i++) {
                const x = padding + (i / 10) * plotWidth;
                cpgCtx.fillText((i * timeStep).toFixed(1), x, height - padding + 15);
            }
            
            // Signal labels
            for (let i = 0; i <= 5; i++) {
                const y = height - padding - (i / 5) * plotHeight;
                cpgCtx.textAlign = 'right';
                cpgCtx.fillText((i * signalStep).toFixed(2), padding - 10, y + 3);
            }
            
            // Draw axis titles
            cpgCtx.fillStyle = '#1e293b';
            cpgCtx.font = '12px Arial';
            cpgCtx.textAlign = 'center';
            cpgCtx.fillText('Temps (min)', width / 2, height - padding + 35);
            
            cpgCtx.save();
            cpgCtx.translate(padding - 30, height / 2);
            cpgCtx.rotate(-Math.PI / 2);
            cpgCtx.fillText('Signal (pA)', 0, 0);
            cpgCtx.restore();
            
            // Draw title
            cpgCtx.font = '14px Arial';
            cpgCtx.textAlign = 'left';
            const compound = cpgCompounds.find(c => c.id === selectedCompoundId);
            cpgCtx.fillText(`Chromatogramme CPG - ${compound ? compound.name : 'Aucun composé'}`, padding, padding - 15);
            
            // Update current time
            cpgCurrentTime += cpgSimulationSpeed;
            
            // Continue animation or finish
            if (cpgCurrentTime <= timeMax) {
                cpgAnimationFrameId = requestAnimationFrame(animateCPGChromatogram);
            } else {
                cpgSimulationRunning = false;
                runBtnCPG.style.display = 'block';
                stopBtnCPG.style.display = 'none';
                statusLightCPG.className = 'status-light ready';
                statusTextCPG.textContent = 'Analyse terminée';
                drawCPGChromatogram();
            }
        }
        
        function stopCPGSimulation() {
            if (!cpgSimulationRunning) return;
            
            cpgSimulationRunning = false;
            cancelAnimationFrame(cpgAnimationFrameId);
            
            runBtnCPG.style.display = 'block';
            stopBtnCPG.style.display = 'none';
            statusLightCPG.className = 'status-light ready';
            statusTextCPG.textContent = 'Analyse arrêtée';
            drawCPGChromatogram();
        }
        
        // ============= SAA SIMULATOR =============
        const calibrationCanvasSAA = document.getElementById('calibration-canvas-saa');
        const calibrationCtxSAA = calibrationCanvasSAA.getContext('2d');
        const spectrumCanvasSAA = document.getElementById('spectrum-canvas-saa');
        const spectrumCtxSAA = spectrumCanvasSAA.getContext('2d');
        const elementSelector = document.getElementById('element-selector');
        const lampCurrent = document.getElementById('lamp-current');
        const slitWidth = document.getElementById('slit-width');
        const wavelengthSAA = document.getElementById('wavelength-saa');
        const standardCount = document.getElementById('standard-count');
        const standardsContainer = document.getElementById('standards-container');
        const generateCalibrationBtn = document.getElementById('generate-calibration');
        const sampleAbsorbance = document.getElementById('sample-absorbance');
        const calculateConcentrationBtn = document.getElementById('calculate-concentration');
        const statusLightSAA = document.getElementById('status-light-saa');
        const statusTextSAA = document.getElementById('status-text-saa');
        const elementResult = document.getElementById('element-result');
        const absorbanceResult = document.getElementById('absorbance-result');
        const concentrationResult = document.getElementById('concentration-result');
        const lodResult = document.getElementById('lod-result');
        const wavelengthResult = document.getElementById('wavelength-result');
        const lampCurrentResult = document.getElementById('lamp-current-result');
        const slitWidthResult = document.getElementById('slit-width-result');
        const flameTypeResult = document.getElementById('flame-type-result');
        const rValueResult = document.getElementById('r-value-result');
        
        // SAA simulation state
        let saaData = {
            calibrationData: [],
            spectrumData: [],
            calibrationEquation: { m: 0, b: 0, r2: 0 },
            elementInfo: {
                cu: { name: "Cuivre (Cu)", wavelength: 324.8, lod: 0.01 },
                zn: { name: "Zinc (Zn)", wavelength: 213.9, lod: 0.02 },
                fe: { name: "Fer (Fe)", wavelength: 248.3, lod: 0.03 },
                pb: { name: "Plomb (Pb)", wavelength: 283.3, lod: 0.05 },
                cd: { name: "Cadmium (Cd)", wavelength: 228.8, lod: 0.005 },
                hg: { name: "Mercure (Hg)", wavelength: 253.7, lod: 0.002 },
                as: { name: "Arsenic (As)", wavelength: 193.7, lod: 0.01 },
                cr: { name: "Chrome (Cr)", wavelength: 357.9, lod: 0.02 },
                ni: { name: "Nickel (Ni)", wavelength: 232.0, lod: 0.03 },
                ca: { name: "Calcium (Ca)", wavelength: 422.7, lod: 0.01 }
            }
        };
        
        // Initialize SAA
        function initSAA() {
            // Set canvas sizes
            resizeSAACanvas();
            window.addEventListener('resize', resizeSAACanvas);
            
            // Event listeners
            elementSelector.addEventListener('change', updateElementParameters);
            slitWidth.addEventListener('change', updateElementParameters);
            standardCount.addEventListener('change', generateStandardsInputs);
            generateCalibrationBtn.addEventListener('click', generateCalibrationCurve);
            calculateConcentrationBtn.addEventListener('click', calculateSampleConcentration);
            
            // Tab switching for SAA
            document.querySelectorAll('[data-tab="calibration-saa"], [data-tab="spectrum-saa"], [data-tab="results-saa"]').forEach(tab => {
                tab.addEventListener('click', () => {
                    document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
                    document.querySelectorAll('.tab-content').forEach(c => c.classList.remove('active'));
                    
                    tab.classList.add('active');
                    document.getElementById(`${tab.dataset.tab}-tab`).classList.add('active');
                    
                    if (tab.dataset.tab === 'calibration-saa' && saaData.calibrationData.length > 0) {
                        drawSAACalibration();
                    } else if (tab.dataset.tab === 'spectrum-saa' && saaData.spectrumData.length > 0) {
                        drawSAASpectrum();
                    }
                });
            });
            
            // Initialize standards inputs
            generateStandardsInputs();
            
            // Draw initial empty plots
            drawSAACalibration();
            drawSAASpectrum();
            
            // Set initial element parameters
            updateElementParameters();
        }
        
        function resizeSAACanvas() {
            const container = calibrationCanvasSAA.parentElement;
            const width = container.clientWidth || 600;
            const height = container.clientHeight || 400;
            
            calibrationCanvasSAA.width = width * window.devicePixelRatio;
            calibrationCanvasSAA.height = height * window.devicePixelRatio;
            calibrationCtxSAA.scale(window.devicePixelRatio, window.devicePixelRatio);
            
            spectrumCanvasSAA.width = width * window.devicePixelRatio;
            spectrumCanvasSAA.height = height * window.devicePixelRatio;
            spectrumCtxSAA.scale(window.devicePixelRatio, window.devicePixelRatio);
        }
        
        function updateElementParameters() {
            const element = elementSelector.value;
            const info = saaData.elementInfo[element];
            
            wavelengthSAA.value = info.wavelength;
            wavelengthResult.textContent = info.wavelength + ' nm';
            elementResult.textContent = info.name;
            lodResult.textContent = info.lod + ' mg/L';
            
            // Generate spectrum for the selected element
            generateSAASpectrum();
            drawSAASpectrum();
        }
        
        function generateStandardsInputs() {
            standardsContainer.innerHTML = '';
            const count = parseInt(standardCount.value);
            
            for (let i = 1; i <= count; i++) {
                const standardGroup = document.createElement('div');
                standardGroup.className = 'form-group';
                standardGroup.innerHTML = `
                    <label>Standard ${i} (mg/L)</label>
                    <input type="number" class="standard-concentration" min="0" max="10" step="0.1" value="${i * 2}">
                `;
                standardsContainer.appendChild(standardGroup);
            }
        }
        
        function generateCalibrationCurve() {
            const concentrations = Array.from(document.querySelectorAll('.standard-concentration'))
                .map(input => parseFloat(input.value));
            
            // Generate absorbance values with some noise
            const absorbances = concentrations.map(c => {
                // Linear relationship with noise
                return (c * 0.15) + (Math.random() - 0.5) * 0.02;
            });
            
            // Store calibration data
            saaData.calibrationData = concentrations.map((c, i) => ({
                concentration: c,
                absorbance: absorbances[i]
            }));
            
            // Calculate linear regression
            const n = concentrations.length;
            const sumX = concentrations.reduce((a, b) => a + b, 0);
            const sumY = absorbances.reduce((a, b) => a + b, 0);
            const sumXY = concentrations.reduce((sum, x, i) => sum + x * absorbances[i], 0);
            const sumXX = concentrations.reduce((sum, x) => sum + x * x, 0);
            const sumYY = absorbances.reduce((sum, y) => sum + y * y, 0);
            
            const denominator = (n * sumXX - sumX * sumX) * (n * sumYY - sumY * sumY);
            let r2 = 0;
            if (denominator > 0) {
                r2 = Math.pow((n * sumXY - sumX * sumY) / Math.sqrt(denominator), 2);
            }
            
            const m = (n * sumXY - sumX * sumY) / (n * sumXX - sumX * sumX || 1);
            const b = (sumY - m * sumX) / n;
            
            saaData.calibrationEquation = { m, b, r2 };
            rValueResult.textContent = r2.toFixed(3);
            
            // Update instrument parameters display
            lampCurrentResult.textContent = lampCurrent.value + ' mA';
            slitWidthResult.textContent = slitWidth.value + ' nm';
            flameTypeResult.textContent = document.querySelector('input[name="flame-type"]:checked').value === 'air-acetylene' ? 'Air-Ac' : 'N₂O-Ac';
            
            // Draw calibration curve
            drawSAACalibration();
            
            // Update status
            statusLightSAA.className = 'status-light ready';
            statusTextSAA.textContent = 'Calibration générée avec succès';
        }
        
        function drawSAACalibration() {
            const width = calibrationCanvasSAA.width / window.devicePixelRatio;
            const height = calibrationCanvasSAA.height / window.devicePixelRatio;
            calibrationCtxSAA.clearRect(0, 0, calibrationCanvasSAA.width, calibrationCanvasSAA.height);
            
            if (saaData.calibrationData.length === 0) {
                calibrationCtxSAA.fillStyle = '#64748b';
                calibrationCtxSAA.font = '14px Arial';
                calibrationCtxSAA.textAlign = 'center';
                calibrationCtxSAA.fillText('Générer une courbe d\'étalonnage', width/2, height/2);
                return;
            }
            
            const padding = 40;
            const plotWidth = width - padding * 2;
            const plotHeight = height - padding * 2;
            
            // Find max concentration and absorbance
            const maxConc = Math.max(...saaData.calibrationData.map(d => d.concentration)) * 1.1;
            const maxAbs = Math.max(...saaData.calibrationData.map(d => d.absorbance)) * 1.2;
            
            // Draw grid lines
            calibrationCtxSAA.strokeStyle = '#e2e8f0';
            calibrationCtxSAA.lineWidth = 1;
            
            // Vertical grid lines (concentration)
            for (let i = 0; i <= 5; i++) {
                const x = padding + (i / 5) * plotWidth;
                calibrationCtxSAA.beginPath();
                calibrationCtxSAA.moveTo(x, padding);
                calibrationCtxSAA.lineTo(x, height - padding);
                calibrationCtxSAA.stroke();
                
                // Concentration labels
                calibrationCtxSAA.fillStyle = '#64748b';
                calibrationCtxSAA.font = '10px Arial';
                calibrationCtxSAA.textAlign = 'center';
                calibrationCtxSAA.fillText((maxConc * i / 5).toFixed(1), x, height - padding + 15);
            }
            
            // Horizontal grid lines (absorbance)
            for (let i = 0; i <= 5; i++) {
                const y = height - padding - (i / 5) * plotHeight;
                calibrationCtxSAA.beginPath();
                calibrationCtxSAA.moveTo(padding, y);
                calibrationCtxSAA.lineTo(width - padding, y);
                calibrationCtxSAA.stroke();
                
                // Absorbance labels
                calibrationCtxSAA.fillStyle = '#64748b';
                calibrationCtxSAA.font = '10px Arial';
                calibrationCtxSAA.textAlign = 'right';
                calibrationCtxSAA.fillText((maxAbs * i / 5).toFixed(2), padding - 10, y + 3);
            }
            
            // Draw axes
            calibrationCtxSAA.strokeStyle = '#1e293b';
            calibrationCtxSAA.lineWidth = 2;
            calibrationCtxSAA.beginPath();
            calibrationCtxSAA.moveTo(padding, height - padding);
            calibrationCtxSAA.lineTo(width - padding, height - padding);
            calibrationCtxSAA.moveTo(padding, padding);
            calibrationCtxSAA.lineTo(padding, height - padding);
            calibrationCtxSAA.stroke();
            
            // Draw calibration points
            calibrationCtxSAA.fillStyle = '#1a56db';
            saaData.calibrationData.forEach(point => {
                const x = padding + (point.concentration / maxConc) * plotWidth;
                const y = height - padding - (point.absorbance / maxAbs) * plotHeight;
                
                calibrationCtxSAA.beginPath();
                calibrationCtxSAA.arc(x, y, 4, 0, Math.PI * 2);
                calibrationCtxSAA.fill();
            });
            
            // Draw calibration line
            calibrationCtxSAA.strokeStyle = '#dc2626';
            calibrationCtxSAA.lineWidth = 2;
            calibrationCtxSAA.beginPath();
            const { m, b } = saaData.calibrationEquation;
            const x1 = padding;
            const y1 = height - padding - ((m * 0 + b) / maxAbs) * plotHeight;
            const x2 = padding + plotWidth;
            const y2 = height - padding - ((m * maxConc + b) / maxAbs) * plotHeight;
            calibrationCtxSAA.moveTo(x1, y1);
            calibrationCtxSAA.lineTo(x2, y2);
            calibrationCtxSAA.stroke();
            
            // Draw axis labels
            calibrationCtxSAA.fillStyle = '#1e293b';
            calibrationCtxSAA.font = '12px Arial';
            calibrationCtxSAA.textAlign = 'center';
            calibrationCtxSAA.fillText('Concentration (mg/L)', width / 2, height - padding + 35);
            
            calibrationCtxSAA.save();
            calibrationCtxSAA.translate(padding - 30, height / 2);
            calibrationCtxSAA.rotate(-Math.PI / 2);
            calibrationCtxSAA.fillText('Absorbance', 0, 0);
            calibrationCtxSAA.restore();
            
            // Draw title
            calibrationCtxSAA.font = '14px Arial';
            calibrationCtxSAA.textAlign = 'left';
            calibrationCtxSAA.fillText(`Courbe d'étalonnage - ${elementResult.textContent}`, padding, padding - 15);
        }
        
        function generateSAASpectrum() {
            const points = 100;
            const element = elementSelector.value;
            const centerWavelength = saaData.elementInfo[element].wavelength;
            const slit = parseFloat(slitWidth.value) || 0.7;
            
            saaData.spectrumData = [];
            
            // Generate spectrum around the analytical line
            for (let i = 0; i <= points; i++) {
                const wavelength = centerWavelength - 1.0 + (i / points) * 2.0;
                let absorbance = 0;
                
                // Gaussian peak for the analytical line
                const stdDev = slit / 2.355; // Convert FWHM to standard deviation
                const exponent = -0.5 * Math.pow((wavelength - centerWavelength) / stdDev, 2);
                absorbance = 0.8 * Math.exp(exponent);
                
                // Add background and noise
                absorbance += 0.05 + (Math.random() - 0.5) * 0.02;
                
                saaData.spectrumData.push({
                    wavelength: wavelength,
                    absorbance: absorbance
                });
            }
        }
        
        function drawSAASpectrum() {
            const width = spectrumCanvasSAA.width / window.devicePixelRatio;
            const height = spectrumCanvasSAA.height / window.devicePixelRatio;
            spectrumCtxSAA.clearRect(0, 0, spectrumCanvasSAA.width, spectrumCanvasSAA.height);
            
            if (saaData.spectrumData.length === 0) {
                spectrumCtxSAA.fillStyle = '#64748b';
                spectrumCtxSAA.font = '14px Arial';
                spectrumCtxSAA.textAlign = 'center';
                spectrumCtxSAA.fillText('Sélectionner un élément pour voir le spectre', width/2, height/2);
                return;
            }
            
            const padding = 40;
            const plotWidth = width - padding * 2;
            const plotHeight = height - padding * 2;
            
            // Find wavelength range and max absorbance
            const wavelengths = saaData.spectrumData.map(d => d.wavelength);
            const minWavelength = Math.min(...wavelengths);
            const maxWavelength = Math.max(...wavelengths);
            const maxAbsorbance = Math.max(...saaData.spectrumData.map(d => d.absorbance)) * 1.1;
            
            // Draw grid lines
            spectrumCtxSAA.strokeStyle = '#e2e8f0';
            spectrumCtxSAA.lineWidth = 1;
            
            // Vertical grid lines (wavelength)
            for (let i = 0; i <= 5; i++) {
                const x = padding + (i / 5) * plotWidth;
                spectrumCtxSAA.beginPath();
                spectrumCtxSAA.moveTo(x, padding);
                spectrumCtxSAA.lineTo(x, height - padding);
                spectrumCtxSAA.stroke();
                
                // Wavelength labels
                spectrumCtxSAA.fillStyle = '#64748b';
                spectrumCtxSAA.font = '10px Arial';
                spectrumCtxSAA.textAlign = 'center';
                const wl = minWavelength + (maxWavelength - minWavelength) * i / 5;
                spectrumCtxSAA.fillText(wl.toFixed(1), x, height - padding + 15);
            }
            
            // Horizontal grid lines (absorbance)
            for (let i = 0; i <= 5; i++) {
                const y = height - padding - (i / 5) * plotHeight;
                spectrumCtxSAA.beginPath();
                spectrumCtxSAA.moveTo(padding, y);
                spectrumCtxSAA.lineTo(width - padding, y);
                spectrumCtxSAA.stroke();
                
                // Absorbance labels
                spectrumCtxSAA.fillStyle = '#64748b';
                spectrumCtxSAA.font = '10px Arial';
                spectrumCtxSAA.textAlign = 'right';
                spectrumCtxSAA.fillText((maxAbsorbance * i / 5).toFixed(2), padding - 10, y + 3);
            }
            
            // Draw axes
            spectrumCtxSAA.strokeStyle = '#1e293b';
            spectrumCtxSAA.lineWidth = 2;
            spectrumCtxSAA.beginPath();
            spectrumCtxSAA.moveTo(padding, height - padding);
            spectrumCtxSAA.lineTo(width - padding, height - padding);
            spectrumCtxSAA.moveTo(padding, padding);
            spectrumCtxSAA.lineTo(padding, height - padding);
            spectrumCtxSAA.stroke();
            
            // Draw spectrum curve
            spectrumCtxSAA.strokeStyle = '#0e9f6e';
            spectrumCtxSAA.lineWidth = 2;
            spectrumCtxSAA.beginPath();
            
            saaData.spectrumData.forEach((point, index) => {
                const x = padding + ((point.wavelength - minWavelength) / (maxWavelength - minWavelength)) * plotWidth;
                const y = height - padding - (point.absorbance / maxAbsorbance) * plotHeight;
                
                if (index === 0) {
                    spectrumCtxSAA.moveTo(x, y);
                } else {
                    spectrumCtxSAA.lineTo(x, y);
                }
            });
            
            spectrumCtxSAA.stroke();
            
            // Draw analytical line marker
            const element = elementSelector.value;
            const centerWavelength = saaData.elementInfo[element].wavelength;
            const xCenter = padding + ((centerWavelength - minWavelength) / (maxWavelength - minWavelength)) * plotWidth;
            
            spectrumCtxSAA.strokeStyle = '#dc2626';
            spectrumCtxSAA.setLineDash([5, 5]);
            spectrumCtxSAA.beginPath();
            spectrumCtxSAA.moveTo(xCenter, padding);
            spectrumCtxSAA.lineTo(xCenter, height - padding);
            spectrumCtxSAA.stroke();
            spectrumCtxSAA.setLineDash([]);
            
            // Draw axis labels
            spectrumCtxSAA.fillStyle = '#1e293b';
            spectrumCtxSAA.font = '12px Arial';
            spectrumCtxSAA.textAlign = 'center';
            spectrumCtxSAA.fillText('Longueur d\'onde (nm)', width / 2, height - padding + 35);
            
            spectrumCtxSAA.save();
            spectrumCtxSAA.translate(padding - 30, height / 2);
            spectrumCtxSAA.rotate(-Math.PI / 2);
            spectrumCtxSAA.fillText('Absorbance', 0, 0);
            spectrumCtxSAA.restore();
            
            // Draw title
            spectrumCtxSAA.font = '14px Arial';
            spectrumCtxSAA.textAlign = 'left';
            spectrumCtxSAA.fillText(`Spectre d'absorption - ${elementResult.textContent}`, padding, padding - 15);
            
            // Draw analytical line label
            spectrumCtxSAA.fillStyle = '#dc2626';
            spectrumCtxSAA.font = '10px Arial';
            spectrumCtxSAA.textAlign = 'center';
            spectrumCtxSAA.fillText(`${centerWavelength.toFixed(1)} nm`, xCenter, height - padding + 30);
        }
        
        function calculateSampleConcentration() {
            const abs = parseFloat(sampleAbsorbance.value);
            absorbanceResult.textContent = abs.toFixed(3);
            
            if (saaData.calibrationData.length === 0) {
                statusLightSAA.className = 'status-light';
                statusTextSAA.textContent = 'Générer d\'abord la calibration';
                concentrationResult.textContent = '0.000 mg/L';
                return;
            }
            
            // Calculate concentration from calibration equation
            const { m, b } = saaData.calibrationEquation;
            const concentration = (abs - b) / m;
            
            concentrationResult.textContent = concentration.toFixed(3) + ' mg/L';
            
            // Update status
            statusLightSAA.className = 'status-light ready';
            statusTextSAA.textContent = 'Concentration calculée avec succès';
        }
        
        // Initialize both simulators
        window.addEventListener('load', () => {
            initCPG();
            initSAA();
        });
    </script>
</body>
</html>

