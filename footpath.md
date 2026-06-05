/* 
Precision Footpath Stamper - Final Version
- Perfect Arc-Length spacing
- Catmull-Rom Spline for curves
- Manual Grouping (Safe for all API versions)
*/

const selectedElements = ea.getViewSelectedElements();
if (selectedElements.length !== 2) {
    new Notice("Select exactly two elements: the stamp and the path.");
    return;
}

const lineTypes = ["line", "arrow", "freedraw"];
const pathEl = selectedElements.find(el => lineTypes.includes(el.type));
const stampEl = selectedElements.find(el => !lineTypes.includes(el.type));

if (!pathEl || !stampEl) {
    new Notice("Select one path and one stamp object.");
    return;
}

const gapInput = await utils.inputPrompt("Enter GAP (px)", "20");
const gap = parseFloat(gapInput) || 20;
const effectiveSpacing = stampEl.width + gap;

const rawPoints = pathEl.points;
if (!rawPoints || rawPoints.length < 2) return;

// --- STEP 1: High-Density Path Generation ---
let densePath = [];
const isRounded = pathEl.roundness && pathEl.roundness.type === 2;

if (isRounded && rawPoints.length > 2) {
    const samplesPerSegment = 50; 
    for (let i = 0; i < rawPoints.length - 1; i++) {
        const p0 = rawPoints[i - 1] || rawPoints[i];
        const p1 = rawPoints[i];
        const p2 = rawPoints[i + 1];
        const p3 = rawPoints[i + 2] || p2;

        for (let t = 0; t < 1; t += 1 / samplesPerSegment) {
            const x = 0.5 * ((2 * p1[0]) + (-p0[0] + p2[0]) * t + (2 * p0[0] - 5 * p1[0] + 4 * p2[0] - p3[0]) * t * t + (-p0[0] + 3 * p1[0] - 3 * p2[0] + p3[0]) * t * t * t);
            const y = 0.5 * ((2 * p1[1]) + (-p0[1] + p2[1]) * t + (2 * p0[1] - 5 * p1[1] + 4 * p2[1] - p3[1]) * t * t + (-p0[1] + 3 * p1[1] - 3 * p2[1] + p3[1]) * t * t * t);
            densePath.push({x, y});
        }
    }
    densePath.push({x: rawPoints[rawPoints.length-1][0], y: rawPoints[rawPoints.length-1][1]});
} else {
    // Linear Interpolation for sharp lines
    for (let i = 0; i < rawPoints.length - 1; i++) {
        const p1 = rawPoints[i];
        const p2 = rawPoints[i+1];
        const segmentDist = Math.sqrt(Math.pow(p2[0]-p1[0], 2) + Math.pow(p2[1]-p1[1], 2));
        const steps = Math.max(10, Math.floor(segmentDist / 5)); 
        for (let t = 0; t < 1; t += 1/steps) {
            densePath.push({ x: p1[0] + (p2[0] - p1[0]) * t, y: p1[1] + (p2[1] - p1[1]) * t });
        }
    }
    densePath.push({x: rawPoints[rawPoints.length-1][0], y: rawPoints[rawPoints.length-1][1]});
}

// --- STEP 2: Constant Spacing Placement & Manual Grouping ---
let accumulatedDistance = effectiveSpacing; 
// Generate a unique Group ID string
const customGroupId = "group_" + Math.random().toString(36).substr(2, 9);

for (let i = 0; i < densePath.length - 1; i++) {
    const pA = densePath[i];
    const pB = densePath[i+1];
    
    const d = Math.sqrt(Math.pow(pB.x - pA.x, 2) + Math.pow(pB.y - pA.y, 2));
    accumulatedDistance += d;

    if (accumulatedDistance >= effectiveSpacing) {
        const angle = Math.atan2(pB.y - pA.y, pB.x - pA.x);
        const targetX = pathEl.x + pB.x;
        const targetY = pathEl.y + pB.y;

        const cloned = JSON.parse(JSON.stringify(stampEl));
        cloned.id = Math.random().toString(36).substr(2, 9);
        
        // Manual Grouping: Excalidraw looks at this array to link elements
        cloned.groupIds = [customGroupId];
        
        cloned.x = targetX - stampEl.width / 2;
        cloned.y = targetY - stampEl.height / 2;
        cloned.angle = angle;
        cloned.seed = Math.floor(Math.random() * 100000);

        ea.elementsDict[cloned.id] = cloned;
        accumulatedDistance -= effectiveSpacing;
    }
}

// --- STEP 3: Finalize ---
ea.addElementsToView();