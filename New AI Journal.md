# AI Use Journal

**Project:** Computational geometry — Fréchet distance and divide-and-conquer  
**Session date:**  07 December 2026







## Tools and model

- **Model used in this session:** OpenAI Codex coding assistant, based on GPT-6. As well as the web interface.


## How I checked and corrected the work

Results from the divide and conquer and Alt Godau algorithms were compared. 
The results from the divide and conquer algorithm were also compared to some simple written down on paper examples.

## My decisions and contribution

I set the constraints and the structure of the code by for example:  
    Setting the runAlgorithm function signature, where the recursion and pruning should happen, what should be passed as parameter to the recursion.
Compared the results with the papers, implemented some parts manually.




## Most important prompts 



# Actual Code Excerpts

The answers below include source excerpts copied from the current project files, rather than only naming those files. They show the implemented code relevant to each prompt; they are excerpts, not a complete copy of every project file.

## Selected box inputs and outputs

**Prompt:** Prompt: Display the selected box's inputs and outputs.

**Answer:** Answer: This is the actual drawing code from `sketch.js` that places input intervals in blue and computed output intervals in red.

```javascript
function drawBoxInputIntervals(step, B, x0, y0, miniSize, rows) {
    if (!step) return;

    // The original box inputs enter on the left and bottom edges (blue).
    stroke(0, 85, 230);
    strokeWeight(4);

    (step.leftInput || []).forEach((interval, index) => {
        if (interval == null) return;

        const segmentJ = Math.floor(B.jMin) + index;
        const cellY = y0 + (rows - segmentJ - 1) * miniSize;
        const x = x0 + B.iMin * miniSize;
        const y1 = cellY + (1 - interval[1]) * miniSize;
        const y2 = cellY + (1 - interval[0]) * miniSize;

        line(x, y1, x, y2);
    });

    (step.bottomInput || []).forEach((interval, index) => {
        if (interval == null) return;

        const segmentI = Math.floor(B.iMin) + index;
        const cellX = x0 + segmentI * miniSize;
        const y = y0 + (rows - B.jMin) * miniSize;
        const x1 = cellX + interval[0] * miniSize;
        const x2 = cellX + interval[1] * miniSize;

        line(x1, y, x2, y);
    });
}

function drawBoxOutputIntervals(step, B, x0, y0, miniSize, rows) {
    if (!step) return;

    // Computed outputs leave on the right and top edges (red).
    stroke(220, 45, 45);
    strokeWeight(4);

    (step.rightOutput || []).forEach((interval, index) => {
        if (interval == null) return;

        const segmentJ = Math.floor(B.jMin) + index;
        const cellY = y0 + (rows - segmentJ - 1) * miniSize;
        const x = x0 + B.iMax * miniSize;
        const y1 = cellY + (1 - interval[1]) * miniSize;
        const y2 = cellY + (1 - interval[0]) * miniSize;

        line(x, y1, x, y2);
    });

    (step.topOutput || []).forEach((interval, index) => {
        if (interval == null) return;

        const segmentI = Math.floor(B.iMin) + index;
        const cellX = x0 + segmentI * miniSize;
        const y = y0 + (rows - B.jMax) * miniSize;
        const x1 = cellX + interval[0] * miniSize;
        const x2 = cellX + interval[1] * miniSize;

        line(x1, y, x2, y);
    });
}

function formatBoundaryIntervals(intervals, startSegment, axis) {
    if (!Array.isArray(intervals)) {
        return "not computed / skipped";
    }
```


## Pruning Rule III

**Prompt:** Prompt: Implement pruning rules that determine simple output boundaries.

**Answer:** Answer: This is the current Rule IIIa/IIIb/IIIc code from `divideandconquer.js`.

```javascript
function runThirdPruningRule(
    P, Q, B, freeIntervals, leftInput, bottomInput, boundary
) {
    const simple = getSimpleBoundaryIntervals(B, freeIntervals, boundary);
    if (!simple.isSimple) return { applied: false };

    const axisStart = boundary === "top" ? B.iMin : B.jMin;

    if (pruningRuleSettings.IIIa && simple.firstCoordinate === null) {
        return {
            applied: true,
            output: simple.intervals,
            event: {
                rule: "III",
                subrule: "a",
                boundary: boundary,
                box: { ...B },
                intervals: simple.intervals,
                reason: `The ${boundary} boundary is simple and has no free points.`
            }
        };
    }

    if (
        pruningRuleSettings.IIIb &&
        simple.firstCoordinate !== null &&
        simple.firstCoordinate <= axisStart + EPS
    ) {
        const cornerReachable = boundary === "top"
            ? isReachableAtCoordinate(leftInput, B.jMin, B.jMax)
            : isReachableAtCoordinate(bottomInput, B.iMin, B.iMax);

        if (cornerReachable) {
            return {
                applied: true,
                output: simple.intervals,
                event: {
                    rule: "III",
                    subrule: "b",
                    boundary: boundary,
                    box: { ...B },
                    intervals: simple.intervals,
                    reason: `The ${boundary} boundary is simple, starts free, and its starting corner is reachable.`
                }
            };
        }
    } else if (
        pruningRuleSettings.IIIc &&
        simple.firstCoordinate !== null &&
        simple.firstCoordinate > axisStart + EPS
    ) {
        const startIsReachable = boundary === "top"
            ? isReachableAtCoordinate(
                bottomInput,
                B.iMin,
                simple.firstCoordinate
            )
            : isReachableAtCoordinate(
                leftInput,
                B.jMin,
                simple.firstCoordinate
            );

        let throughPathIsFree = false;
        let via = null;

        if (startIsReachable && boundary === "top") {
            const fixedP = pointAtCurveParameter(P, simple.firstCoordinate);
            throughPathIsFree = isCurveSubpathInsideFreeSpace(
                fixedP,
                Q,
                B.jMin,
                B.jMax
            );
            via = {
                x: simple.firstCoordinate,
                yMin: B.jMin,
                yMax: B.jMax
            };
        } else if (startIsReachable) {
            const fixedQ = pointAtCurveParameter(Q, simple.firstCoordinate);
            throughPathIsFree = isCurveSubpathInsideFreeSpace(
                fixedQ,
                P,
                B.iMin,
                B.iMax
            );
            via = {
                y: simple.firstCoordinate,
                xMin: B.iMin,
                xMax: B.iMax
            };
        }

        if (startIsReachable && throughPathIsFree) {
            return {
                applied: true,
                output: simple.intervals,
                event: {
                    rule: "III",
                    subrule: "c",
                    boundary: boundary,
                    box: { ...B },
                    intervals: simple.intervals,
                    via: via,
                    reason: `The first free point on the ${boundary} boundary is reachable through a free segment inside the box.`
                }
            };
        }
    }

    return { applied: false };
}

function runPruningRules(
    P, Q, B, rootB, freeIntervals, leftInput, bottomInput, requestedOutputs
```

## Rule orchestration and Rule IV

**Prompt:** Prompt: Apply the pruning rule IV during divide and conquer.

**Answer:** Answer: This code runs the enabled rules in order, records their events, and skips a redundant outer output under Rule IV.

```javascript
function runPruningRules(
    P, Q, B, rootB, freeIntervals, leftInput, bottomInput, requestedOutputs
) {
    const events = [];
    let box = { ...B };
    let currentLeftInput = copyReachableIntervals(leftInput);
    let currentBottomInput = copyReachableIntervals(bottomInput);
    const wantRight = requestedOutputs.right;
    const wantTop = requestedOutputs.top;
    const firstRule = pruningRuleSettings.I
        ? runFirstPruningRule(box, currentLeftInput, currentBottomInput)
        : { applied: false };

    if (firstRule.applied) {
        events.push({
            rule: "I",
            box: { ...box },
            reason: "Both inputs are empty, so both outputs are empty."
        });

        return {
            box: box,
            leftInput: currentLeftInput,
            bottomInput: currentBottomInput,
            rightOutput: wantRight ? firstRule.rightOutput : null,
            topOutput: wantTop ? firstRule.topOutput : null,
            events: events,
            terminal: true,
            shrink: null
        };
    }

    const secondRule = pruningRuleSettings.II
        ? runSecondPruningRule(box, currentLeftInput, currentBottomInput)
        : { applied: false };

    let shrink = null;
    if (secondRule.applied) {
        const before = { ...box };
        box = secondRule.box;
        currentLeftInput = secondRule.leftInput;
        currentBottomInput = secondRule.bottomInput;
        shrink = {
            axis: secondRule.axis,
            offset: secondRule.offset,
            before: before,
            after: { ...box },
            removedBox: { ...secondRule.removedBox }
        };
        events.push({
            rule: "II",
            ...shrink,
            reason: secondRule.axis === "j"
                ? "The bottom input is empty; the box is cut at the first reachable point on the left."
                : "The left input is empty; the box is cut at the first reachable point on the bottom."
        });
    }

    if (
        boxCellCount(box.iMin, box.iMax) === 1 &&
        boxCellCount(box.jMin, box.jMax) === 1
    ) {
        return {
            box: box,
            leftInput: currentLeftInput,
            bottomInput: currentBottomInput,
            rightOutput: wantRight ? undefined : null,
            topOutput: wantTop ? undefined : null,
            events: events,
            terminal: false,
            shrink: shrink
        };
    }

    let rightOutput = wantRight ? undefined : null;
    let topOutput = wantTop ? undefined : null;
    const useSimpleBoundaryRules =
        pruningRuleSettings.IIIa ||
        pruningRuleSettings.IIIb ||
        pruningRuleSettings.IIIc;

    if (wantTop && useSimpleBoundaryRules) {
        const topRule = runThirdPruningRule(
            P, Q, box, freeIntervals,
            currentLeftInput, currentBottomInput, "top"
        );
        if (topRule.applied) {
            topOutput = topRule.output;
            events.push(topRule.event);
        }
    }

    if (wantRight && useSimpleBoundaryRules) {
        const rightRule = runThirdPruningRule(
            P, Q, box, freeIntervals,
            currentLeftInput, currentBottomInput, "right"
        );
        if (rightRule.applied) {
            rightOutput = rightRule.output;
            events.push(rightRule.event);
        }
    }

    const touchesGlobalTop = box.jMax === rootB.jMax;
    const touchesGlobalRight = box.iMax === rootB.iMax;

    // Rule IV removes an external output once the other side is known.
    if (pruningRuleSettings.IV && touchesGlobalTop && isFullyKnownBoundaryOutput(rightOutput) && wantTop) {
        topOutput = null;
        events.push({
            rule: "IV",
            boundary: "top",
            box: { ...box },
            reason: "The box touches the diagram's top edge. Any path through it to the endpoint must cross its right boundary, which is already known, so the top output is unnecessary."
        });
    } else if (pruningRuleSettings.IV && touchesGlobalRight && isFullyKnownBoundaryOutput(topOutput) && wantRight) {
        rightOutput = null;
        events.push({
            rule: "IV",
            boundary: "right",
            box: { ...box },
            reason: "The box touches the diagram's right edge. Any path through it to the endpoint must cross its top boundary, which is already known, so the right output is unnecessary."
        });
    }

    return {
        box: box,
        leftInput: currentLeftInput,
        bottomInput: currentBottomInput,
        rightOutput: rightOutput,
```

## Pruning graph

**Prompt:** Prompt: Show the pruning decision in a separate graph.

**Answer:** Answer: This is the current `drawPruningDiagram` implementation in `sketch.js`, including the removed area, retained-box outline, Rule II boundary edge, and rule text.

```javascript
function drawPruningDiagram(cells, previousDiagramBottom) {
    if (!cells || cells.length === 0 || boxSteps.length === 0) return;

    const rows = cells.length;
    const cols = cells[0].length;
    const mainCellSize = Math.min(
        CELL_SIZE,
        Math.max(35, (width - 480) / cols),
        Math.max(35, (height - 220) / rows)
    );
    const x0 = Math.max(
        440,
        width - (cols * mainCellSize + 90)
    );
    const titleY = previousDiagramBottom + 105;
    const xGrid = x0;
    const yGrid = titleY + 40;
    const cellSize = Math.min(24, 420 / cols, 220 / rows);
    const step = boxSteps[currentBoxStep];
    const originalB = step.originalB || step.B;
    const effectiveB = step.effectiveB || step.B;
    const events = step.ruleEvents || [];

    push();

    noStroke();
    fill(0);
    textAlign(LEFT);
    textSize(20);
    text("Pruning decisions for the selected box", x0, titleY);
    textSize(12);
    text(
        `Step ${currentBoxStep + 1}/${boxSteps.length} | ` +
        `Box [${originalB.iMin}, ${originalB.iMax}] x ` +
        `[${originalB.jMin}, ${originalB.jMax}]`,
        x0,
        titleY + 20
    );

    // Free-space grid for the pruning event currently selected by the stepper.
    for (let j = 0; j < rows; j++) {
        for (let i = 0; i < cols; i++) {
            fill(250);
            stroke(185);
            strokeWeight(1);
            rect(
                xGrid + i * cellSize,
                yGrid + (rows - 1 - j) * cellSize,
                cellSize,
                cellSize
            );
        }
    }

    // Rule I resolves the whole box without descending into children.
    if (events.some(event => event.rule === "I")) {
        noStroke();
        fill(215, 55, 55, 45);
        rect(
            xGrid + originalB.iMin * cellSize,
            yGrid + (rows - originalB.jMax) * cellSize,
            (originalB.iMax - originalB.iMin) * cellSize,
            (originalB.jMax - originalB.jMin) * cellSize
        );
    }

    // Shade the portion discarded by Rule II, then outline the retained box.
    for (const event of events.filter(item => item.rule === "II")) {
        const removed = event.removedBox;
        if (!removed) continue;

        noStroke();
        fill(100, 100, 100, 155);
        rect(
            xGrid + removed.iMin * cellSize,
            yGrid + (rows - removed.jMax) * cellSize,
            (removed.iMax - removed.iMin) * cellSize,
            (removed.jMax - removed.jMin) * cellSize
        );
    }

    drawPruningOutline(
        originalB,
        xGrid,
        yGrid,
        cellSize,
        rows,
        [45, 45, 45],
        2
    );

    if (
        effectiveB.iMin !== originalB.iMin ||
        effectiveB.iMax !== originalB.iMax ||
        effectiveB.jMin !== originalB.jMin ||
        effectiveB.jMax !== originalB.jMax
    ) {
        drawPruningOutline(
            effectiveB,
            xGrid,
            yGrid,
            cellSize,
            rows,
            [45, 45, 45],
            4
        );
    }

    // Rule II moves one side of the box. Draw that new, empty input edge
    // explicitly, as in the paper's box-shrinking illustration.
    for (const event of events.filter(item => item.rule === "II")) {
        const after = event.after;
        if (!after) continue;

        stroke(210, 55, 55);
        strokeWeight(3);
        if (event.axis === "j") {
            const newBottomY = yGrid + (rows - after.jMin) * cellSize;
            line(
                xGrid + after.iMin * cellSize,
                newBottomY,
                xGrid + after.iMax * cellSize,
                newBottomY
            );
        } else if (event.axis === "i") {
            const newLeftX = xGrid + after.iMin * cellSize;
            line(
                newLeftX,
                yGrid + (rows - after.jMin) * cellSize,
                newLeftX,
                yGrid + (rows - after.jMax) * cellSize
            );
        }
    }

    drawPruningInputs(step, xGrid, yGrid, cellSize, rows);

    for (const event of events) {
        drawPruningBoundaryMark(event, xGrid, yGrid, cellSize, rows);
    }

    noStroke();
    fill(0);
    textSize(12);
    textAlign(LEFT);
    text(
        "Dark outline = original | Bold outline = after II | Gray = removed | " +
        "Red edge = new empty boundary | Rose fill = I",
        x0,
        yGrid + rows * cellSize + 22
    );
    text(
        "Dark blue edges = inputs | Red/green/blue = IIIa/b/c | " +
        "Dashed blue = IIIc witness | Purple dashes = IV",
        x0,
        yGrid + rows * cellSize + 37
    );

    let detailY = yGrid + rows * cellSize + 60;
    textSize(13);

    if (events.length === 0) {
        const message = step.type === "cell"
            ? "No pruning rule applied: this box was propagated as a single cell."
            : step.type === "complete"
                ? "This is the final summary step; it does not apply a pruning rule."
                : "No pruning rule applied to this box; the recursive call was split.";
        fill(0);
        text(message, x0, detailY);
        detailY += 18;
    } else {
        for (const event of events) {
            const label = event.rule === "III"
                ? `Rule III${event.subrule} on the ${event.boundary} boundary: ${event.reason}`
                : event.rule === "IV"
                    ? `Rule IV skips the ${event.boundary} output: ${event.reason}`
                    : `Rule ${event.rule}: ${event.reason}`;
            const wrapped = wrapCanvasText(
                label,
                Math.max(180, width - x0 - 30)
            );

            fill(0);
            for (const lineText of wrapped) {
                text(lineText, x0, detailY);
                detailY += 16;
            }
        }
    }

    pop();

    return detailY + 20;
```




## Introduction, formula, and free-space diagram

**Prompt:** Prompt: Add the introduction, Fréchet formula, and free-space diagram explanation with the curves.

**Answer:** Answer: These are the actual HTML excerpts in `explanation.html`: the introduction text, MathML definition, and the curve/free-space visualization elements.

```html
      <section class="chapter" id="chapter-1">
        <span class="chapter-number">01</span>
        <h2>Introduction</h2>
        <p class="chapter-copy">
          Trajectories appear in many settings, including GPS tracking, handwriting, and motion capture. Comparing two trajectories is not as simple as measuring the distance between points at matching times: the same path may be followed at different speeds. The Fréchet distance accounts for this by comparing curves while preserving their order.
        </p>
        <p class="chapter-copy">
          Imagine a person and a dog walking along separate curves, connected by a leash. They may change speed, but neither may walk backwards. For each possible traversal, the leash must be long enough to cover the greatest separation between them. The Fréchet distance is the shortest leash length possible over all such traversals.
        </p>
        <p class="chapter-copy">
          This project explores how to decide whether two curves can be traversed with a leash no longer than a chosen threshold. It visualizes the free-space diagram, where pairs of points close enough to each other form the free space, and a monotone path through that space represents a valid traversal. The project then illustrates how a divide-and-conquer algorithm processes the diagram in boxes and uses pruning rules to avoid unnecessary work.
        </p>
      </section>

      <section class="chapter" id="chapter-2">
        <span class="chapter-number">02</span>
        <h2>The Fréchet Distance</h2>
        <p class="chapter-copy">
          A traversal describes how a person and a dog move along curves π and σ at the same time. They can change speed or pause, but they must keep moving forward from the start of each curve to its end. For any chosen pair of traversals, the leash must be long enough for the greatest separation they reach.
        </p>
        <div class="equation" role="math" aria-label="The Fréchet distance is the infimum over valid parameterizations f and g of the maximum distance between the curves during the traversal.">
          <math display="block">
            <mrow>
              <msub><mi>d</mi><mi>F</mi></msub>
              <mo>(</mo><mi>π</mi><mo>,</mo><mi>σ</mi><mo>)</mo>
              <mo>:=</mo>
              <munder>
                <mo>inf</mo>
                <mrow>
                  <mi>f</mi><mo>∈</mo><msub><mi>T</mi><mi>n</mi></msub>
                  <mo>,</mo><mspace width="0.35em"/>
                  <mi>g</mi><mo>∈</mo><msub><mi>T</mi><mi>m</mi></msub>
                </mrow>
              </munder>
              <mspace width="0.35em"/>
              <munder>
                <mo>max</mo>
                <mrow>
                  <mi>t</mi><mo>∈</mo><mo>[</mo><mn>0</mn><mo>,</mo><mn>1</mn><mo>]</mo>
                </mrow>
              </munder>
              <mspace width="0.25em"/>
              <mo>‖</mo>
              <mi>π</mi><mo>(</mo><mi>f</mi><mo>(</mo><mi>t</mi><mo>)</mo><mo>)</mo>
              <mo>−</mo>
              <mi>σ</mi><mo>(</mo><mi>g</mi><mo>(</mo><mi>t</mi><mo>)</mo><mo>)</mo>
              <mo>‖</mo>
            </mrow>
          </math>
        </div>
        <p class="chapter-copy">
          Here, f and g are valid continuous, nondecreasing parameterizations of the two curves. The maximum finds the greatest distance between the walkers during one traversal; the infimum chooses the pair of traversals that makes that greatest distance as small as possible. That smallest possible worst-case separation is the Fréchet distance.
        </p>
        <p class="chapter-copy">
          In this project, we also ask the decision version of the question: for a chosen leash length δ, does there exist a traversal whose leash never exceeds δ? The free-space diagram turns that question into a reachability problem.
        </p>
      </section>

      <section class="chapter" id="chapter-3">
        <span class="chapter-number">03</span>
        <h2>The Free-Space Diagram</h2>
        <p class="chapter-copy">
          The free-space diagram turns pairs of positions on the curves into points on a grid. Progress along curve P is on the horizontal axis, and progress along curve Q is on the vertical axis. Each cell pairs one segment of P with one segment of Q. A point in a cell is free when the two corresponding curve positions are at most δ apart.
        </p>
        <p class="chapter-copy">
          Green shows free space and red shows non-free space for the δ value used in the sketch. A continuous path that moves only right and upward from the lower-left corner to the upper-right corner represents a valid traversal of both curves. Blue marks show reachable boundary intervals; the purple line shows one valid traversal when the endpoint is reachable. 
          Below there is an example of two curves P and Q and their free-space diagram that will be inspected further in chapter 05 and 08.
        </p>
        <div class="visual-pair">
          <figure class="visual-card">
            <h3>Curves P and Q</h3>
            <svg class="curve-figure" viewBox="0 10 490 290" role="img" aria-labelledby="curve-title curve-description">
              <title id="curve-title">The two polygonal curves from the project sketch</title>
              <desc id="curve-description">Curve P is blue and curve Q is orange. Vertices are labelled in order.</desc>
              <path d="M43 262 L155 145 L270 145 L270 34 L214 201 L329 201 L442 144" fill="none" stroke="#1976d2" stroke-width="4" stroke-linejoin="round" stroke-linecap="round" />
              <path d="M162 260 L75 178 L89 92 L342 76 L334 242 L423 195 L307 183 L416 115 L459 167" fill="none" stroke="#e67e22" stroke-width="4" stroke-linejoin="round" stroke-linecap="round" />
              <g fill="#1976d2" font-family="system-ui, sans-serif" font-size="12">
                <circle cx="43" cy="262" r="5"/><text x="52" y="254">P1</text>
                <circle cx="155" cy="145" r="5"/><text x="164" y="137">P2</text>
                <circle cx="270" cy="145" r="5"/><text x="279" y="137">P3</text>
                <circle cx="270" cy="34" r="5"/><text x="279" y="26">P4</text>
                <circle cx="214" cy="201" r="5"/><text x="223" y="193">P5</text>
                <circle cx="329" cy="201" r="5"/><text x="338" y="193">P6</text>
                <circle cx="442" cy="144" r="5"/><text x="450" y="136">P7</text>
              </g>
              <g fill="#e67e22" font-family="system-ui, sans-serif" font-size="12">
                <circle cx="162" cy="260" r="5"/><text x="170" y="253">Q1</text>
                <circle cx="75" cy="178" r="5"/><text x="84" y="172">Q2</text>
                <circle cx="89" cy="92" r="5"/><text x="98" y="84">Q3</text>
                <circle cx="342" cy="76" r="5"/><text x="350" y="68">Q4</text>
                <circle cx="334" cy="242" r="5"/><text x="343" y="236">Q5</text>
                <circle cx="423" cy="195" r="5"/><text x="431" y="209">Q6</text>
                <circle cx="307" cy="183" r="5"/><text x="316" y="176">Q7</text>
                <circle cx="416" cy="115" r="5"/><text x="424" y="109">Q8</text>
                <circle cx="459" cy="167" r="5"/><text x="467" y="161">Q9</text>
              </g>
            </svg>
            <figcaption>Blue is P; orange is Q. These are the default vertices defined in <code>sketch.js</code>.</figcaption>
          </figure>

          <figure class="visual-card">
            <h3>Free-space diagram · δ = 140</h3>
            <canvas class="free-space-plot" id="free-space-plot" width="720" height="500" role="img" aria-label="Free-space diagram for curves P and Q with leash threshold delta 140"></canvas>
            <div class="diagram-legend" aria-label="Diagram legend">
              <span class="legend-item"><span class="legend-swatch" style="background:#00b400"></span>Free</span>
              <span class="legend-item"><span class="legend-swatch" style="background:#c83232"></span>Non-free</span>
              <span class="legend-item"><span class="legend-swatch" style="background:#0050ff"></span>Reachable</span>
              <span class="legend-item"><span class="legend-swatch" style="background:#b400dc"></span>Traversal path</span>
            </div>
            <div class="reachability-status" id="reachability-status" aria-live="polite"></div>
            <figcaption>Each grid cell corresponds to one segment pair. The plot uses the example curves, threshold, reachable intervals, and traversal path from the sketch’s algorithm.</figcaption>
          </figure>
        </div>
      </section>

      <section class="chapter" id="chapter-4">
```




## Walking-leash path playback

**Prompt:** Prompt: Add a 0-to-1 slider that moves points along both curves and draws the leash.

**Answer:** Answer: This is the current path sampling and walking-leash drawing code from `sketch.js`.

```javascript
function pointAlongFrechetPath(path, progress) {
    let length = 0;
    const steps = path.slice(1).map((point, index) => {
        const previous = path[index];
        const size = Math.hypot(point[0] - previous[0], point[1] - previous[1]);
        length += size;
        return size;
    });
    if (length === 0) return path[0];

    let distance = progress * length;
    for (let index = 0; index < steps.length; index++) {
        const size = steps[index];
        if (distance <= size || index === steps.length - 1) {
            const part = size === 0 ? 0 : distance / size;
            const a = path[index];
            const b = path[index + 1];
            return [a[0] + part * (b[0] - a[0]), a[1] + part * (b[1] - a[1])];
        }
        distance -= size;
    }
    return path[path.length - 1];
}

function drawWalkingLeashView(result, panelY) {
    const panelHeight = 350;
    const panelX = 24;
    const panelWidth = width - 48;
    const path = result && result.path;

    push();
    fill(255);
    stroke(205, 215, 228);
    strokeWeight(1);
    rect(panelX, panelY, panelWidth, panelHeight, 14);
    noStroke();
    fill(22, 34, 56);
    textAlign(CENTER, TOP);
    textSize(20);
    text("Walking leash from the D&C path", width / 2, panelY + 16);

    if (!path || path.length < 2) {
        if (pathPlaybackSlider) pathPlaybackSlider.elt.disabled = true;
        fill(102, 117, 139);
        textSize(14);
        text(
            result && result.endpointReachable
                ? "D&C found the endpoint, but could not reconstruct a path."
                : "No matching path exists for this δ.",
            width / 2,
            panelY + 110
        );
        pop();
        if (pathPlaybackSlider) pathPlaybackSlider.position(width / 2 - 180, panelY + 155);
        return panelY + panelHeight;
    }

    if (pathPlaybackSlider) pathPlaybackSlider.elt.disabled = false;
    const progress = pathPlaybackSlider ? Number(pathPlaybackSlider.value()) : 0;
    const [s, t] = pointAlongFrechetPath(path, progress);
    const walkerP = pointAtCurveParameter(P, s);
    const walkerQ = pointAtCurveParameter(Q, t);
    const points = P.concat(Q);
    const minX = Math.min(...points.map(point => point.x));
    const maxX = Math.max(...points.map(point => point.x));
    const minY = Math.min(...points.map(point => point.y));
    const maxY = Math.max(...points.map(point => point.y));
    const scale = Math.min((width - 140) / Math.max(1, maxX - minX), 210 / Math.max(1, maxY - minY));
    const drawnWidth = (maxX - minX) * scale;
    const drawnHeight = (maxY - minY) * scale;
    const left = (width - drawnWidth) / 2;
    const top = panelY + 55 + (220 - drawnHeight) / 2;
    const map = point => ({
        x: left + (point.x - minX) * scale,
        y: top + (point.y - minY) * scale
    });

    for (const [curve, color] of [[P, "#1976D2"], [Q, "#E67E22"]]) {
        stroke(color);
        strokeWeight(3);
        noFill();
        beginShape();
        for (const point of curve) {
            const screen = map(point);
            vertex(screen.x, screen.y);
        }
        endShape();
    }

    const screenP = map(walkerP);
    const screenQ = map(walkerQ);
    stroke(180, 0, 220);
    strokeWeight(3);
    line(screenP.x, screenP.y, screenQ.x, screenQ.y);
    noStroke();
    fill("#1976D2");
    ellipse(screenP.x, screenP.y, 16, 16);
    fill("#E67E22");
    ellipse(screenQ.x, screenQ.y, 16, 16);

    fill(22, 34, 56);
    textSize(12);
    text(
        `s = ${s.toFixed(2)}   |   t = ${t.toFixed(2)}   |   leash = ${Math.hypot(walkerP.x - walkerQ.x, walkerP.y - walkerQ.y).toFixed(1)}   |   δ = ${delta}`,
        width / 2,
        panelY + 294
    );
    pop();

    if (pathPlaybackSlider) pathPlaybackSlider.position(width / 2 - 180, panelY + 315);
    return panelY + panelHeight;
}

// Slider setup in setup()
    pathPlaybackSlider = createSlider(0, 1, 0, 0.001);
    pathPlaybackSlider.style('width', '360px');
    pathPlaybackSlider.input(() => redraw());

    button = createButton("Clear");
    button.position(30, 485);
    button.mousePressed(resetpoints);
```

## Pruning and heuristic experiment controls

**Prompt:** Prompt: Let me toggle pruning rules and heuristics and compare the results.

**Answer:** Answer: These are the current experiment controls in `sketch.js` and greedy-filter code in `divideandconquer.js`. The interface reports that D&C still runs after the greedy filter.

```javascript
function createPruningPanel() {
    pruningPanel = createDiv();
    pruningPanel.position(15, 620);
    pruningPanel.style("width", "205px");
    pruningPanel.style("padding", "10px 12px");
    pruningPanel.style("background", "#ffffff");
    pruningPanel.style("border", "1px solid #9aa5b1");
    pruningPanel.style("border-radius", "6px");
    pruningPanel.style("box-shadow", "0 2px 8px rgba(0, 0, 0, 0.15)");
    pruningPanel.style("font-family", "Arial, sans-serif");
    pruningPanel.style("font-size", "13px");
    pruningPanel.style("z-index", "10");

    const heading = createDiv("Pruning rules");
    heading.parent(pruningPanel);
    heading.style("font-weight", "bold");
    heading.style("margin-bottom", "5px");

    const rules = [
        ["I", "Rule I"],
        ["II", "Rule II"],
        ["IIIa", "Rule IIIa"],
        ["IIIb", "Rule IIIb"],
        ["IIIc", "Rule IIIc"],
        ["IV", "Rule IV"]
    ];

    for (const [key, label] of rules) {
        const checkbox = createCheckbox(label, pruningRuleSettings[key]);
        checkbox.parent(pruningPanel);
        checkbox.style("display", "block");
        checkbox.style("margin", "3px 0");
        if (key.startsWith("III")) checkbox.style("padding-left", "12px");

        checkbox.changed(() => {
            pruningRuleSettings[key] = checkbox.checked();
            rebuildFreeSpaceAnalysis(false, false);
        });
        pruningCheckboxes[key] = checkbox;
    }

    const heuristicHeading = createDiv("Heuristic filter");
    heuristicHeading.parent(pruningPanel);
    heuristicHeading.style("font-weight", "bold");
    heuristicHeading.style("margin-top", "8px");

    greedyCheckbox = createCheckbox("Run basic Greedy heuristic", greedySettings.enabled);
    greedyCheckbox.parent(pruningPanel);
    greedyCheckbox.style("display", "block");
    greedyCheckbox.style("margin", "3px 0");
    greedyCheckbox.changed(() => {
        greedySettings.enabled = greedyCheckbox.checked();
        rebuildFreeSpaceAnalysis(false, false);
    });

    const enableAllButton = createButton("Enable all pruning rules");
    enableAllButton.parent(pruningPanel);
    enableAllButton.style("display", "block");
    enableAllButton.style("width", "100%");
    enableAllButton.style("margin-top", "6px");
    enableAllButton.mousePressed(() => {
        for (const key of Object.keys(pruningRuleSettings)) {
            pruningRuleSettings[key] = true;
            pruningCheckboxes[key].checked(true);
        }
        rebuildFreeSpaceAnalysis(false, false);
    });

    const baselineButton = createButton("Set current as baseline");
    baselineButton.parent(pruningPanel);
    baselineButton.style("display", "block");
    baselineButton.style("width", "100%");
    baselineButton.style("margin-top", "5px");
    baselineButton.mousePressed(() => {
        pruningBaselineSteps = boxSteps.length;
        updatePruningExperimentSummary();
    });

    pruningStepsLabel = createDiv();
    pruningStepsLabel.parent(pruningPanel);
    pruningStepsLabel.style("margin-top", "8px");
    greedyStatusLabel = createDiv();
    greedyStatusLabel.parent(pruningPanel);
    greedyStatusLabel.style("margin-top", "5px");
    greedyStatusLabel.style("font-size", "11px");
    updatePruningExperimentSummary();
}

// Screenshot example.
var P = [
  new Point(43, 262),
  new Point(155, 145),
  new Point(270, 145),
  new Point(270, 34),
  new Point(214, 201),
  new Point(329, 201),
  new Point(442, 144)
];

var Q = [

// Greedy filter in divideandconquer.js
function runGreedyFilter(P, Q) {
    const isClose = (i, j) => {
        const dx = P[i].x - Q[j].x;
        const dy = P[i].y - Q[j].y;
        return dx * dx + dy * dy <= delta * delta;
    };
    const distanceSquared = ([i, j]) => {
        const dx = P[i].x - Q[j].x;
        const dy = P[i].y - Q[j].y;
        return dx * dx + dy * dy;
    };

    let i = 0;
    let j = 0;
    const path = [[i, j]];
    if (!isClose(i, j)) return { status: "unknown", moves: 0, path: path };

    while (i < P.length - 1 || j < Q.length - 1) {
        const moves = [
            [i + 1, j],
            [i, j + 1],
            [i + 1, j + 1]
        ].filter(([nextI, nextJ]) =>
            nextI < P.length && nextJ < Q.length && isClose(nextI, nextJ)
        );

        if (moves.length === 0) {
            return { status: "unknown", moves: path.length - 1, path: path };
        }

        moves.sort((a, b) => distanceSquared(a) - distanceSquared(b));
        [i, j] = moves[0];
        path.push([i, j]);
    }

    return { status: "close", moves: path.length - 1, path: path };
}

function reconstructDCDiagramPath(P, Q, result) {
    if (!result.endpointReachable) return null;

    const cols = P.length - 1;
    const rows = Q.length - 1;
    const rightEnd = result.reachableRight[rows - 1][cols - 1];
    const topEnd = result.reachableTop[rows - 1][cols - 1];
    const rightWorks = rightEnd && rightEnd[1] >= 1 - EPS;
    const topWorks = topEnd && topEnd[1] >= 1 - EPS;
    if (!rightWorks && !topWorks) return null;
```


**Prompt:**  what are the  reachable intervals you talk about in this image ? (Algorithm 1 from Alt Godau)
Answer:
In this algorithm, reachable intervals are the portions of the free-space intervals that can actually be reached from the starting point \((0,0)\) by a monotone path.

The distinction is:
- \(L^F_{ij}\), \(B^F_{ij}\): geometrically feasible intervals. They tell you where the two points are within distance \(\delta\).
- \(L^R_{ij}\), \(B^R_{ij}\): reachable intervals. They tell you which of those feasible points can be reached from \((0,0)\), while moving forward along both curves.

- 2. What does the algorithm do?
Look at the initialization lines in your screenshot:
for i := 1 to p determine B^R_i,1;
for j := 1 to q determine L^R_1,j;


These calculate reachable intervals along the bottom and left outer boundaries, starting from \((0,0)\).

Then the nested loops:
for i := 1 to p
    for j := 1 to q
        construct L^R_i+1,j and B^R_i,j+1


Calculate the reachable intervals on the right and top boundaries of each cell.

In other words, reachability propagates from the bottom-left towards the top-right.
3. How does this translate to your code?
You should eventually have something like:
reachable[j][i] = {
    Lr: null,
    Br: null,
    Rr: null,
    Tr: null
};


And your free intervals separately:
freeIntervals[j][i] = {
    Lf: ...,
    Bf: ...,
    Rf: ...,
    Tf: ...
};


**Prompt:**  for i:=1 to p do determine B; 
Answer:  This line:
\[
\text{for } i:=1 \text{ to } p \text{ determine } B^R_{i,1}
\]

means that you initialize the reachable intervals along the bottom boundary of the entire free-space diagram, starting from \((0,0)\).

Remember:
- \(B^F_{i,1}\) is the free interval on the bottom of cell \(C_{i,1}\).
- \(B^R_{i,1}\) is the part of that interval reachable from \((0,0)\).
1. How do you calculate it?
The first thing to check is whether the starting point is free:
\[
\|P(0)-Q(0)\|\leq\delta
\]

If it isn't, no traversal is possible.

If it is, you can propagate along the bottom boundary.

The bottom boundary corresponds to \(Q\) staying at its first vertex \(Q(0)\), while P moves forward.

For each cell, the rule is:
\[
B^R_{i,1}=
\begin{cases}
B^F_{i,1} & \text{if the previous bottom boundary is reachable}\\
\varnothing & \text{otherwise}
\end{cases}
\]

More precisely, once the previous bottom interval is reachable, every point in the current bottom free interval can be reached by continuing forward along the bottom boundary.
2. Implement it
You can write:
function initializeReachableBottom(curveP, curveQ, freeIntervals) {

    const p = curveP.length - 1;
    const reachableBottom = [];

    // Starting point must be free.
    const dx = curveP[0].x - curveQ[0].x;
    const dy = curveP[0].y - curveQ[0].y;

    if (dx * dx + dy * dy > delta * delta) {
        return reachableBottom;
    }

    let canContinue = true;

    for (let i = 0; i < p; i++) {

        const Bf = freeIntervals[0][i].B;

        if (!canContinue || Bf === null) {
            reachableBottom[i] = null;
            canContinue = false;
        } else {
            reachableBottom[i] = Bf;
        }
    }

    return reachableBottom;
}


3. Call it
In setup():
cells = buildFreeSpaceDiagram(P, Q);

const freeIntervals = computeLfAndBf(cells);

const reachableBottom = initializeReachableBottom(
    P,
    Q,
    freeIntervals
);

console.log("Reachable bottom:", reachableBottom);


Plus more prompts about Alt Godau and other detached parts from the algorithm from various web interface instances
