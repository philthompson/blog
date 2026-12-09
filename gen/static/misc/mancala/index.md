[//]: # (gen-title: Mancala - philthompson.me)

[//]: # (gen-keywords: AI, programming, LLM, Claude, Claude Code, vibecoding, mancala, kalah, adam optimization)

[//]: # (gen-description: JavaScript Mancala for playing against AI opponents)

[//]: # (gen-meta-end)

<!--

play against a Mancala-playing NN, or allow two NNs to play each other

this is a page for a blog that renders markdown (with python's markdown_it,
    which passes HTML through as it is) and puts it in its own page, with its
    own header, footer and background -- so it's all HTML, everything visible
    is inside the #mancala element, and every style is limited to it -- to
    keep it a single block for the markdown renderer, the #mancala element has
    no blank lines in it (a blank line would end the HTML, and the lines after
    it would be read as markdown), while the <script> and <style> blocks can
    have them -- serve-webpage.sh builds mancala.html from it to try it locally

this page is meant to stay minimal: vanilla JS only, and it loads nothing
    external (no CDN scripts, stylesheets, fonts or other libraries) -- only
    the local p5 (../p5-v1.9.0.min.js) and the network .js files next to it,
    each fetched when it's first chosen (see NETWORK_FILES), so the page must
    be served over http (like with serve-webpage.sh), not opened as a file

game rules: Kalah, with 6 pits per side and 4 seeds per pit
- sowing skips the opponent's bank
- if the last seed lands in the player's own bank, they take another turn
- if the last seed lands in one of the player's own empty pits, they
    capture it plus any seeds in the opposite pit
- the game ends when the player to move has no seeds in their pits, and
    the other player keeps the seeds remaining on their side

-->

<style>
/* every rule starts with #mancala, so it changes nothing on the blog page
   around it (and wins over the blog's rules for the same elements), and the
   --colors are set on #mancala from the chosen color palette (see PALETTES) */
#mancala {
	color-scheme: var(--scheme);
	/* no padding at the sides in a narrow window (up to 37.5rem, 600 pixels at
	   the usual 16-pixel rem), so the board can use the whole width (the text
	   inside has its own padding) */
	padding: 0;
	box-sizing: border-box; /* so fitWidth()'s width includes the padding */
	border-radius: 8px;
	background: var(--background);
	color: var(--text);
	font-family: system-ui, -apple-system, "Segoe UI", Helvetica, Arial, sans-serif;
	text-align: center;
}
@media (min-width: 37.5rem) { #mancala { padding: 0 0.75rem; } }
#mancala h1, #mancala h2, #mancala h3, #mancala p { color: inherit; font-family: inherit; text-align: inherit; }
#mancala .title { padding: 2.5rem 1rem 0.25rem; }
#mancala h1 { margin: 0; font-size: 3rem; font-weight: 700; letter-spacing: -0.03em; }
#mancala .subtitle { margin: 0.3rem 0 0; color: var(--muted); font-size: 1.05rem; }
#mancala #board { padding: 0.5rem 0; }
#mancala #board h3 { margin: 0.4rem 0; min-height: 1.4em; font-size: 1rem; font-weight: 600; color: var(--label); }
#mancala #turn { margin: 0 0 1rem; font-size: 1.15rem; font-weight: 600; }
#mancala #controls { display: flex; flex-wrap: wrap; justify-content: center; align-items: end; gap: 0.75rem 1rem; padding: 0 1rem; }
#mancala #controls label { display: flex; flex-direction: column; gap: 0.3rem; font-size: 0.8rem; color: var(--muted); text-align: left; }
#mancala select, #mancala button { font: inherit; font-size: 0.95rem; padding: 0.5rem 0.9rem; border: 1px solid var(--control-border); border-radius: 8px; background: var(--control); color: inherit; }
#mancala button { cursor: pointer; background: var(--accent); border-color: var(--accent); color: var(--accent-text); }
#mancala button:disabled { opacity: 0.35; cursor: default; }
#mancala #options { display: flex; flex-wrap: wrap; justify-content: center; align-items: center; gap: 0.75rem 2rem; margin-top: 1rem; }
#mancala #options label { display: inline-flex; align-items: center; gap: 0.5rem; font-size: 0.95rem; cursor: pointer; }
#mancala #options label[hidden] { display: none; }
/* a checkbox styled as an on/off switch */
#mancala .switch input { appearance: none; position: relative; margin: 0; width: 2.4rem; height: 1.4rem; border-radius: 1rem; background: var(--control-border); cursor: pointer; transition: background 0.15s; }
#mancala .switch input::before { content: ""; position: absolute; top: 0.2rem; left: 0.2rem; width: 1rem; height: 1rem; border-radius: 50%; background: #fff; transition: transform 0.15s; }
#mancala .switch input:checked { background: var(--accent); }
#mancala .switch input:checked::before { transform: translateX(1rem); }
#mancala #stats { padding: 1.5rem 1rem 3rem; }
#mancala #stats div { max-width: 36rem; margin: 0 auto; padding: 0.25rem 1.5rem 1rem; background: var(--card); border-radius: 12px; box-shadow: 0 1px 3px var(--shadow); line-height: 1.6; }
#mancala #stats h3 { margin: 1rem 0 0.25rem; font-size: 1rem; }
#mancala #stats p:empty, #mancala #stats div:empty { display: none; }
#mancala .credit { max-width: 36rem; margin: 0 auto; padding: 0 1rem 2rem; color: var(--muted); font-size: 0.75rem; line-height: 1.5; }
#mancala #help-button { width: 2.3rem; height: 2.3rem; padding: 0; border-radius: 50%; font-weight: 700; }
#mancala dialog { max-width: 26rem; padding: 0.5rem 1.5rem 1.25rem; border: 1px solid var(--control-border); border-radius: 12px; background: var(--card); color: var(--text); box-shadow: 0 8px 30px var(--shadow); text-align: left; line-height: 1.5; }
#mancala dialog::backdrop { background: rgba(0, 0, 0, 0.5); }
#mancala dialog form { margin: 0; text-align: right; }
#mancala button.secondary { background: var(--control); border-color: var(--control-border); color: inherit; }
</style>

<script src="../p5-v1.9.0.min.js"></script>

<script>
// the board is BOARD_WIDTH_REM wide (1100 pixels at the usual 16-pixel rem),
//   or as wide as the page has room for, if that's less (like on a phone) --
//   then the spacing and the pits get narrower in proportion, but the seeds
//   (and their text) shrink only by the square root of that, and the board's
//   height by its 3/4 power, so they stay easy to see, and the banks get wider
//   than the pits if they need to, to fit 6 seeds across (see layoutBoard())
const BOARD_WIDTH_REM = 68.75;
let dispWidth;
let dispHeight;
let roundRectRadius;
let padding;
let pitWidth;
let bankWidth;
let pitHeight;
let seedScale; // the seeds' size (and their text's) relative to an 1100-pixel board's
let seedSize;
const pitsPerSide = 6;
const GHOST_SEED_OPACITY = 0.1; // see Pit.ghostSeeds
// color palettes, chosen with the select box that the C key shows -- "page"
//   holds the page's CSS --colors, and the rest are the canvas's colors:
//   two-color gradients from top to bottom (or, for seeds, from the
//   highlight to the edge), with [player 0 (bottom), player 1 (top)] pairs
const PALETTES = {
	'Dark 1': {
		page: {
			scheme: 'dark',
			background: 'radial-gradient(ellipse at top, #2e231c, #161110 70%)',
			text: '#f1e4d6', muted: '#a8968a', label: '#cdbcad',
			control: '#2a211c', 'control-border': '#4d3f35',
			accent: '#e0a458', 'accent-text': '#1c1512',
			card: '#241c17', shadow: 'rgba(0, 0, 0, 0.4)',
		},
		board: ['#3d2c21', '#1f1610'],
		boardEdge: ['#a37c58', '#3a281c'], // top left to bottom right
		pits: [['#1a110c', '#3f2a1d'], ['#0f1716', '#253330']],
		seeds: [['#ffdca8', '#c4701d'], ['#b4f0e4', '#25897a']],
		turnOutline: 'rgba(240, 190, 120, 0.8)',
		text: '#f3e3cf',
	},
	'Light 1': {
		page: {
			scheme: 'light',
			background: '#eceef1',
			text: '#24272c', muted: '#6b7280', label: '#4b5563',
			control: '#fff', 'control-border': '#cfd3da',
			accent: '#24272c', 'accent-text': '#fff',
			card: '#fff', shadow: 'rgba(0, 0, 0, 0.08)',
		},
		board: ['#43464e', '#25272c'],
		boardEdge: ['#6e727c', '#1b1d21'],
		pits: [['#86696a', '#ad9494'], ['#69698a', '#9494b3']],
		seeds: [['#f29a9a', '#9a3a3a'], ['#9a9af2', '#3a3a9a']],
		turnOutline: 'rgba(235, 235, 235, 0.9)',
		text: '#f5f5f5',
	},
};
let palette;

// sets the page's --colors with a style rule for #mancala, so it works
//   before the #mancala element is there
const paletteStyle = document.head.appendChild(document.createElement('style'));
function applyPalette(name) {
	palette = PALETTES[name];
	paletteStyle.textContent = '#mancala { ' + Object.entries(palette.page).map(([k, v]) => '--' + k + ': ' + v + ';').join(' ') + ' }';
}
applyPalette('Dark 1'); // the default, applied right away so the page never shows without colors

// fills a rounded rectangle with a top-to-bottom gradient of two colors
function gradientRect(x, y, w, h, [top, bottom], radius) {
	const gradient = drawingContext.createLinearGradient(0, y, 0, y + h);
	gradient.addColorStop(0, top);
	gradient.addColorStop(1, bottom);
	drawingContext.fillStyle = gradient;
	rect(x, y, w, h, radius);
}

// draws a seed as a glassy bead: a radial gradient in the colors of the
//   player whose side it started on, with its highlight up and to the left
function drawSeed(x, y, seed) {
	const r = seedSize / 2;
	const gradient = drawingContext.createRadialGradient(x - r * 0.35, y - r * 0.35, r * 0.1, x, y, r);
	gradient.addColorStop(0, palette.seeds[seed.owner][0]);
	gradient.addColorStop(1, palette.seeds[seed.owner][1]);
	drawingContext.fillStyle = gradient;
	circle(x, y, seedSize);
}
let seedsInHand = [];
let destinationPitIndexes = [];

let playerSelect = [];
let advanceBtn;
let newGameBtn;
// how long a computer player's chosen move is shown before auto-play makes it
//   (at 1x speed)
const AUTO_PLAY_DELAY_MS = 700;
// the "Play speed" select's multiplier (like 2 for "2x") for a computer
//   player's moves: how fast its seeds move and how long auto-play waits --
//   a human's moves always go at 1x
function computerSpeed() {
	return ML_PLAYER_NN_BY_INDEX[currentPlayerTurn] ? parseFloat(document.getElementById('play-speed').value) : 1;
}
let waitingForAdvanceSinceMs = 0;
// true while a new game's first player is a computer player that hasn't
//   been told to begin yet (see restartGame())
let waitingToBegin = false;

let statsWinsPlayer = [];
let statsLossesPlayer = [];
let statsDrawsPlayer = [];
let statsWinMarginPlayer = [];
let statsLossMarginPlayer = [];

const WAITING_FOR_PLAYER = 0;
const PIECES_MOVING_FROM_HAND = 1;
const PIECES_MOVING_TO_BANK = 2;
const WAITING_FOR_ADVANCE = 3;
const ADJUSTING_NEURAL_NETWORK_WEIGHTS = 10;
const GAME_OVER = -1;
const CANCEL_EVERYTHING = -100;
let donePrintingCancelOutput = false;
//const SIMULATION_CTX = {
//	'ownBank': null,
//	'oppBank': null,
//	'matchesToPlayPerPair': 1, // can probably remove this and do something else, but it'll change fewer lines to just use this for now
//	'pitWinProbability': null,
//	'matchHasStarted': false,
//	'gamesPlayed': 0.0,
//	'idxZeroNetGamesWon': 0.0,
//	'initialPlayerTurn': 0
//};
let initialPlayerTurn = 0;
let currentPlayerTurn = 0;
let currentState = WAITING_FOR_PLAYER;
let movingSeed = null;
const HUMAN_PLAYER_INDEX = -1;
const ML_PLAYER_NN_BY_INDEX = {
	0: null,
	1: null
};
// the networks to choose from, each fetched from its .js file (next to this
//   page) the first time it's chosen -- mancala-arena.html lists the same ones
//   -- these are nn-convert.py's f16 copies, a quarter of the size, which
//   played as well as the full ones in arena (December 2026)
const NETWORK_FILES = {
	'Level 0': '../../s/mancala/mancala-rust-ml-bin-1792270282-lvl0-f16.js',
	'Level 1': '../../s/mancala/mancala-rust-ml-bin-1792271040-lvl1-f16.js',
	'Level 2': '../../s/mancala/mancala-rust-ml-bin-1792285608-lvl2-f16.js',
	'Level 3': '../../s/mancala/mancala-rust-ml-bin-1792305228-lvl3-f16.js',
	'Level 4': '../../s/mancala/mancala-rust-ml-bin-1792403132-lvl4-f16.js',
	'Level 5': '../../s/mancala/mancala-rust-ml-bin-1792573657-lvl5-f16.js',
	'Level 6': '../../s/mancala/mancala-rust-ml-bin-1793038122-lvl6-f16.js',
	'Level 7': '../../s/mancala/mancala-rust-ml-bin-1793305009-lvl7-f16.js',
	'Level 8': '../../s/mancala/mancala-rust-ml-bin-1793696806-lvl8-f16.js',
	'Level 9': '../../s/mancala/mancala-rust-ml-bin-1793765047-lvl9-f16.js',
	'Level 10': '../../s/mancala/mancala-rust-ml-bin-1793802617-lvl10-f16.js',
	'Level 11': '../../s/mancala/mancala-rust-ml-bin-1793846650-lvl11-f16.js',
	'Level 12': '../../s/mancala/mancala-rust-ml-bin-1795266857-lvl12-f16.js',
	'Level 13': '../../s/mancala/mancala-rust-ml-bin-1796735506-lvl13-f16.js',
};
// how many times as long each network's training would have taken without
//   ml's faster forward passes (November 1, 2026), so its training time can be
//   compared with the earlier levels' -- networks not listed here were trained
//   without them -- lvl8's is from the Mac's training log: its data was built
//   at 33,814 games per second, against 9,518 in the earlier 250x6 runs with
//   the old code, and its training and benchmarks took 210s and 41.5s per loop
//   with the old code, against 186s and 8s -- larger networks gain more, so
//   lvl9's and lvl10's data building speedups (3.87x and 3.94x) are from a
//   fit of the new code's runs' seconds per game to a fixed overhead plus
//   each game's network work, with the old code's network work 4.67x as
//   slow, to match the earlier runs (see "Faster forward passes" in
//   training-improvements.md), and lvl11's (4.19x), lvl12's (4.16x) and
//   lvl13's (4.27x) from the same fit
const TRAINING_HOURS_FACTOR = {
	'mancala-rust-ml-bin-1793696806-lvl8-f16.js': 2.64,
	'mancala-rust-ml-bin-1793765047-lvl9-f16.js': 2.81,
	'mancala-rust-ml-bin-1793802617-lvl10-f16.js': 2.69,
	'mancala-rust-ml-bin-1793846650-lvl11-f16.js': 2.90,
	'mancala-rust-ml-bin-1795266857-lvl12-f16.js': 3.50,
	'mancala-rust-ml-bin-1796735506-lvl13-f16.js': 3.66,
};
const NN_BY_NAME = {}; // the networks loaded so far (see loadNetwork())
// how long a network's file may take to load, with retries, before the
//   load-failed dialog offers to try again
const LOAD_TIMEOUT_MS = 5000;
let loadingNetwork = null; // the name of the network changePlayer() is loading

let runningSimulation = false;
let namePairStatsOutputParagraph;
let player0Label;
let player1Label;
let statusParagraph;
//let gamesToSimulatePerMatchup = 11; // odd number
//let logMatchupsAndResults = false; // hashing the NNs really slows down generating a new batch of NNs for a new tournament

//let tournamentNextRound = [];
//let tournamentCurrRound = [];
//let tournamentBest = [];
//let tournamentEntrants = 0;
//let tournamentsCompleted = 0;
//let numberOfTournamentsToRun = 99999;
//let tournamentFinalistsToKeep = 8; // some power of 2
//let totalEntrants = 0; // when loading a saved NN, this is initialized from this value therein
//
//let speedGamesCounter = 100000;
//let speedTimeMsCounter = Date.now();
//let drawDelayCounter = 1000;
//let seedDrawCounter = 1000;

const INITIAL_SEEDS_IN_PIT = 4;
const pits = [];
let capturedPits = [];

let fpsParagraph;
let fpsLastTime = 0;
const ANIMATION_FPS = 90;
const STILL_FPS = 1;

// thanks to https://gist.github.com/vaiorabbit/5657561
// 32 bit FNV-1a hash
// Ref.: http://isthe.com/chongo/tech/comp/fnv/
const FNV1_32A_INIT = 0x811c9dc5;
function fnv32a(str) {
	let hval = FNV1_32A_INIT;
	for (let i = 0; i < str.length; ++i) {
		hval ^= str.charCodeAt(i);
		hval += (hval << 1) + (hval << 4) + (hval << 7) + (hval << 8) + (hval << 24);
	}
	return hval >>> 0;
}
// version of above FNV-1a that doesn't take string
//   input -- instead it takes one 32-bit input,
//   mixes in each byte separately, and returns another
//   32-bit output
const MASK_32B_1 = 0b11111111000000000000000000000000;
const MASK_32B_2 = 0b00000000111111110000000000000000;
const MASK_32B_3 = 0b00000000000000001111111100000000;
const MASK_32B_4 = 0b00000000000000000000000011111111;
function fnv32a_32bitint(int32b) {
	let hval = FNV1_32A_INIT;
	hval ^= (int32b & MASK_32B_1);
	hval += (hval << 1) + (hval << 4) + (hval << 7) + (hval << 8) + (hval << 24);
	hval ^= (int32b & MASK_32B_2);
	hval += (hval << 1) + (hval << 4) + (hval << 7) + (hval << 8) + (hval << 24);
	hval ^= (int32b & MASK_32B_3);
	hval += (hval << 1) + (hval << 4) + (hval << 7) + (hval << 8) + (hval << 24);
	hval ^= (int32b & MASK_32B_4);
	hval += (hval << 1) + (hval << 4) + (hval << 7) + (hval << 8) + (hval << 24);
	return hval >>> 0;
}
function test_fnv32a_32bitint() {
	const buckets = [];
	for (let i = 0; i <= 10; i++) {
		buckets.push(0);
	}
	for (let i = 0; i < 10000; i++) {
		buckets[Math.floor(fasterRandom(0,10))] += 1;
	}
	console.log("random values 0-10, Math.floor(), then placed in buckets: [" + buckets + "]");
}
// this appears to confirm FNV-1a doesn't repeat itself
//   after 100 million iterations
function test_fnv32a_repeat(iters) {
	const origHash = fnv32a(str(Date.now()));
	let newHash = fnv32a_32bitint(origHash);
	for (let i = 0; i < iters-1; i++) {
		if (newHash === origHash) {
			console.log("repeat hash DETECTED after [" + (i+1) + "] iterations");
			return;
		}
		newHash = fnv32a_32bitint(newHash);
	}
	console.log("repeat hash not detected after [" + iters + "] iterations");
}

let fasterRandomUsage = 2000000;
let fasterRandomHash = null;
// since bit shifting clamps number values to 32-bit unsigned
//   values, the maximum value the hash can have is this
//   BUT since we want the upper bound to be exclusive, we'll
//   add one to this
const MAX_UNSIGNED_HASH = (0b11111111111111111111111111111111) + 1;
function fasterRandom(minInclusive, maxExclusive) {
	if (fasterRandomUsage++ > 1000000) {
		fasterRandomUsage = 0;
		fasterRandomHash = fnv32a(str(Date.now()));
		//console.log("re-seeded FNV-1a PRNG with the current time");
	}
	fasterRandomHash = fnv32a_32bitint(fasterRandomHash);
	const valueAsFrac = fasterRandomHash / MAX_UNSIGNED_HASH;
	return minInclusive + (valueAsFrac * (maxExclusive - minInclusive));
}

// thanks to https://stackoverflow.com/a/36481059/259456
const TWO_PI = 2.0 * Math.PI;
function fasterRandomGaussian(mean, stddev) {
	const u = 1 - fasterRandom(0, 1); // Converting [0,1) to (0,1]
	const v = fasterRandom(0, 1);
	const z = Math.sqrt(-2.0 * Math.log(u)) * Math.cos(TWO_PI * v);
	return (z * stddev) + mean;
}

function createShuffledArray(fromInclusive, toInclusive) {
	const ordered = [];
	for (let i = fromInclusive; i <= toInclusive; i++) {
		ordered.push(i);
	}
	const shuffled = [];
	let idx;
	for (let i = fromInclusive; i <= toInclusive; i++) {
		if (ordered.length == 1) {
			shuffled.push(ordered.pop());
		} else {
			idx = Math.floor(fasterRandom(0, ordered.length));
			shuffled.push(ordered.splice(idx, 1)[0]);
		}
	}
	return shuffled;
}

function swish(input) {
	return input / (1.0 + Math.exp(-input));
}

function swishDerivative(input) {
	const exp = Math.exp(-input);
	return (1 + exp + (input * exp)) / Math.pow(1 + exp, 2);
}

function sigmoid(input) {
	// sigmoid function, thanks to https://dev.to/venture/writing-a-neural-network-in-javascript-2020-intro-to-neural-networks-2c4n
	return 1.0 / (1.0 + Math.exp(-input));
}

// thanks to https://math.stackexchange.com/questions/78575/derivative-of-sigmoid-function-sigma-x-frac11e-x
function sigmoidDerivative(input) {
	const s = sigmoid(input);
	return s * (1 - s);
}

function leakyRelu(input) {
	return input <= 0 ? 0.05 * input : input;
}

function leakyReluDerivative(input) {
	return input <= 0 ? 0.05 : 1;
}

class Neuron {
	constructor(weights, bias_input) {
		this.weights = weights; // an array of floats
		this.bias_input = bias_input; // a number
	}

	process_input(inputs) {
		// start with the bias_input
		let sum = this.bias_input;
		// mulitply each input by its (corresponding by array position) weight
		inputs.forEach((value, index) => sum += value * this.weights[index]);
		// sigmoid function, thanks to https://dev.to/venture/writing-a-neural-network-in-javascript-2020-intro-to-neural-networks-2c4n
		//return 1.0 / (1.0 + Math.exp(-sum));
		//return sigmoid(sum);
		//return swish(sum);
		return leakyRelu(sum);
	}

	mutate(pctToChange, doUniform, initFactor) {
		for (let i = 0; i < this.weights.length; i++) {
			if (fasterRandom(0.0, 1.0) > pctToChange) {
				continue;
			}
			this.weights[i] = doUniform ? (fasterRandom(-1, 1) * initFactor) : (fasterRandomGaussian(0, 1) * initFactor);
		}
		// leave 80% of the biases unchanged
		if (fasterRandom(0.0, 1.0) < 0.8) {
			return;
		}
		this.bias_input = doUniform ? fasterRandom(-0.2, 0.2) : fasterRandomGaussian(0, 0.1);
	}
}

class NeuronLayer {
	constructor(neurons, numberOfInputs, json = null) {
		if (json !== null) {
			this.numberOfInputs = json.numberOfInputs;
			this.neurons = [];
			for (let i = 0; i < json.neuronWeights.length; i++) {
				this.neurons.push(new Neuron(json.neuronWeights[i], json.neuronBias[i]));
			}
		} else {
			// initialize with random weights and biases
			// https://www.youtube.com/watch?v=8krd5qKVw-Q
			// - each weight is normally distributed around 0 w/ stanard deviation of 1
			// - then multiply each weight by sqrt(1/n) where n is the number of
			//     neurons in the layer
			const initFactor = Math.sqrt(1/neurons);
			this.numberOfInputs = numberOfInputs;
			this.neurons = [];
			for (let i = 0; i < neurons; i++) {
				let weights = [];
				for (let j = 0; j < numberOfInputs; j++) {
					weights.push(fasterRandomGaussian(0, 1) * initFactor);
				}
				//this.neurons.push(new Neuron(weights, random(-1, 1)));
				// initialize bias to 0 when using gradient descent learning,
				//   but for randomized genetic algorithm approach use
				//   some small value
				this.neurons.push(new Neuron(weights, fasterRandomGaussian(0, 0.1)));
			}
		}
	}

	export_to_json() {
		const json = {
			neuronWeights: [],
			neuronBias: []
		};
		for (const neuron of this.neurons) {
			json.neuronWeights.push(neuron.weights);
			json.neuronBias.push(neuron.bias_input);
		}
		return json;
	}

	process_input(inputs) {
		return this.neurons.map((n) => n.process_input(inputs));
	}

	mutate(pctToChange, doUniform) {
		const initFactor = Math.sqrt(1/this.neurons.length);
		for (const neuron of this.neurons) {
			neuron.mutate(pctToChange, doUniform, initFactor);
		}
	}
}

// an IEEE half-precision float's bits as a number (DataView's getFloat16 is
//   too new to count on)
function float16(bits) {
	const exponent = (bits >> 10) & 0x1f, fraction = bits & 0x3ff;
	const magnitude = exponent == 0 ? fraction * 2 ** -24 :
		exponent == 31 ? (fraction == 0 ? Infinity : NaN) : (1 + fraction / 1024) * 2 ** (exponent - 15);
	return bits & 0x8000 ? -magnitude : magnitude;
}

// converts a network in the binary .js format that ml writes (see
//   nn-convert.py), or its smaller f32 or f16 copies, to the JSON form that
//   NeuralNet reads: its "weights" are every bias and weight (layer by layer,
//   each neuron's bias and then its weights) as little-endian 8-, 4- or 2-byte
//   floats, padded with zeros to a multiple of 4 bytes, encoded with Python's
//   base85 alphabet, where each 5 digits (most significant first) are 4 bytes
//   of a big-endian number, and "layers" has each layer's [neurons, inputs] --
//   the other keys (like play_power) are kept, and a network already in the
//   JSON form is returned as-is
function decodeBinaryNN(nn) {
	if (nn.format === undefined) {
		return nn;
	}
	const size = {'f64le-b85': 8, 'f32le-b85': 4, 'f16le-b85': 2}[nn.format];
	if (size === undefined) {
		throw new Error('unknown network format: ' + nn.format);
	}
	const b85Chars = '0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz!#$%&()*+-;<=>?@^_`{|}~';
	const bytes = new DataView(new ArrayBuffer(nn.weights.length / 5 * 4));
	for (let i = 0; i < nn.weights.length; i += 5) {
		let word = 0;
		for (let j = i; j < i + 5; j++) {
			word = (word * 85) + b85Chars.indexOf(nn.weights[j]);
		}
		bytes.setUint32(i / 5 * 4, word);
	}
	let offset = 0;
	const nextValue = () => {
		offset += size;
		return size == 8 ? bytes.getFloat64(offset - 8, true) :
			size == 4 ? bytes.getFloat32(offset - 4, true) : float16(bytes.getUint16(offset - 2, true));
	};
	const layers = nn.layers.map(([neurons, inputs]) => {
		const layer = {neuronWeights: [], neuronBias: []};
		for (let n = 0; n < neurons; n++) {
			layer.neuronBias.push(nextValue());
			const weights = [];
			for (let w = 0; w < inputs; w++) {
				weights.push(nextValue());
			}
			layer.neuronWeights.push(weights);
		}
		return layer;
	});
	if (Math.ceil(offset / 4) * 4 != bytes.byteLength) {
		throw new Error('the network has ' + bytes.byteLength + ' bytes of weights, but its layers need ' + offset);
	}
	const json = {};
	for (const k in nn) {
		if (["format","layers","weights"].indexOf(k) == -1) {
			json[k] = nn[k];
		}
	}
	json.inputLayer = layers[0];
	json.hiddenLayers = layers.slice(1, -1);
	json.outputLayer = layers[layers.length - 1];
	return json;
}

class NeuralNet {
	constructor(json = null, inputs = -1, inputNeurons = -1, hiddenLayerNeurons = -1, hiddenLayers = -1, outputNeurons = -1) {
		if (json !== null) {
			this.restore_from_json(json);
		} else {
			this.inputLayer = new NeuronLayer(inputNeurons, inputs);
			this.hiddenLayers = [];
			for (let i = 0; i < hiddenLayers; i++) {
				const hiddenLayerInputs = i == 0 ? inputNeurons : hiddenLayerNeurons;
				this.hiddenLayers.push(new NeuronLayer(hiddenLayerNeurons, hiddenLayerInputs));
			}
			this.outputLayer = new NeuronLayer(outputNeurons, hiddenLayerNeurons);
			this.generation = 1;
			this.totalEntrants = 0;
			this.gamesPlayed = 0;
			this.gamesWon = 0;
			this.tournamentsWon = 0;
			this.tournamentsEntered = 1;
			this.ancestorTournamentsEntered = 0;
		}
		this.updateHashId();
	}

	restore_from_json(json) {
		this.inputLayer = new NeuronLayer(-1, -1, json.inputLayer);
		this.hiddenLayers = [];
		for (let i = 0; i < json.hiddenLayers.length; i++) {
			this.hiddenLayers.push(new NeuronLayer(-1, -1, json.hiddenLayers[i]));
		}
		this.outputLayer = new NeuronLayer(-1, -1, json.outputLayer);
		this.generation = json.generation;
		this.totalEntrants = json.totalEntrants;
		this.gamesPlayed = json.gamesPlayed || 0;
		this.gamesWon = json.gamesWon || 0;
		this.tournamentsWon = json.tournamentsWon || 0;
		this.tournamentsEntered = json.tournamentsEntered || 1;
		this.ancestorTournamentsEntered = json.ancestorTournamentsEntered || 0;
		// see playAITurn() (1 for networks saved without it)
		this.playPower = json.play_power || 1;
	}

	export_to_json(additionalStuff = null) {
		const json = {
			inputLayer: this.inputLayer.export_to_json(),
			hiddenLayers: [],
			outputLayer: this.outputLayer.export_to_json(),
			generation: this.generation,
		};
		for (const layer of this.hiddenLayers) {
			json.hiddenLayers.push(layer.export_to_json());
		}
		// include things that shouldn't be inherited or included in hash
		if (additionalStuff !== null) {
			for (const k in additionalStuff) {
				json[k] = additionalStuff[k];
			}
		}
		return JSON.stringify(json, null, "");
	}

	process_input(inputs) {
		let layerOutput = this.inputLayer.process_input(inputs);
		for (const layer of this.hiddenLayers) {
			layerOutput = layer.process_input(layerOutput);
		}
		return this.outputLayer.process_input(layerOutput);
	}

	mutate(pctToChange, doUniform) {
		this.inputLayer.mutate(pctToChange, doUniform);
		for (const layer of this.hiddenLayers) {
			layer.mutate(pctToChange, doUniform);
		}
		this.outputLayer.mutate(pctToChange, doUniform);
		if (logMatchupsAndResults) {
			updateHashId();
		} else {
			this.hashId = 0;
		}
		this.generation += 1;
	}

	updateHashId() {
		this.hashId = fnv32a(this.export_to_json());
	}

	getHashId() {
		return this.hashId;
	}
}

class SeedMovement {
	constructor(startPos, endPos, seed, destinationPitIndex) {
		this.seed = seed;
		this.startPos = startPos;
		this.endPos = endPos;
		this.destinationPitIndex = destinationPitIndex;
		if (runningSimulation) {
			this.fracComplete = 1.0;
			this.fracStep = 1.0;
		} else {
			this.fracComplete = 0.0;
			// take about 1/4 second to reach the end position
			this.fracStep = 4.0 * computerSpeed() / frameRate();
		}
	}

	updateAndDraw() {
		this.fracComplete += this.fracStep;
		if (this.fracComplete > 1.0) {
			this.fracComplete = 1.0;
		}
		drawSeed(lerp(this.startPos.x, this.endPos.x, this.fracComplete), lerp(this.startPos.y, this.endPos.y, this.fracComplete), this.seed);
		//circle(this.endPos.x, this.endPos.y, seedSize);
		return this.fracComplete == 1.0;
	}
}

class Seed {
	// owner: the player whose side the seed started on, which picks its colors
	constructor(owner) {
		this.owner = owner;
	}
}

class Pit {
	// placed on the board by place()
	constructor(seedCount, doSquareArrangement, playerIndex, isBank, index) {
		this.seeds = [];
		this.doSquareArrangement = doSquareArrangement;
		this.playerIndex = playerIndex;
		this.isBank = isBank;
		this.index = index;
		this.resetWithNewSeeds(seedCount);
		this.annotation = null;
	}

	place(x, y, width, height) {
		this.x = x;
		this.y = y;
		this.width = width;
		this.height = height;
		this.midX = this.x + (this.width / 2);
		this.midY = this.y + (this.height / 2);
	}

	resetWithNewSeeds(seedCount) {
		this.seeds = [];
		// faint copies of the seeds just picked up from this pit, shown until a
		//   seed lands here or the turn ends
		this.ghostSeeds = [];
		for (let i = 0; i < seedCount; i++) {
			this.seeds.push(new Seed(this.playerIndex));
		}
	}

	drawAnnotation(note, size = 44 * seedScale) {
		noStroke();
		// p5 draws text in black unless fill() was called, but fill() also
		//   skips a color it thinks is already set, though a gradient may have
		//   replaced it, so this does both
		fill(palette.text);
		drawingContext.fillStyle = palette.text;
		textFont('Helvetica');
		textSize(size);
		textAlign(CENTER, CENTER);
		text(note, this.midX, this.y + this.height - 24 * seedScale);
	}

	drawSeedCount() {
		////fill(pitColors[this.playerIndex]);
		////stroke(220,220,220);
		////strokeWeight(4);
		////fill(boardColor);
		//fill(seedColors[this.playerIndex]);
		//noStroke();
		//textFont('Helvetica');
		//textSize(dispWidth * 0.04);
		//textAlign(CENTER, CENTER);
		//text(this.seeds.length, this.midX, this.y + this.height - 24);
		this.drawAnnotation(str(this.seeds.length));
	}

	draw() {
		if (currentPlayerTurn == this.playerIndex) {
			stroke(palette.turnOutline);
			strokeWeight(4 * seedScale);
		} else {
			noStroke();
		}
		gradientRect(this.x, this.y, this.width, this.height, palette.pits[this.playerIndex], roundRectRadius);
		noStroke();
		drawSeeds(this.midX, this.midY, this.seeds, this.doSquareArrangement);
		drawingContext.globalAlpha = GHOST_SEED_OPACITY;
		drawSeeds(this.midX, this.midY, this.ghostSeeds, this.doSquareArrangement);
		drawingContext.globalAlpha = 1;
		if (this.annotation !== null) {
			// a move's output, like "x0.523", small enough to fit in its pit
			this.drawAnnotation(this.annotation, Math.min(22 * seedScale, this.width / 2.6));
		}
	}

	wasClicked(clickX, clickY) {
		return currentState == WAITING_FOR_PLAYER && !this.isBank &&
			currentPlayerTurn == this.playerIndex &&
			this.seeds.length > 0 &&
			clickX > this.x && clickX < (this.x + this.width) &&
			clickY > this.y && clickY < (this.y + this.height);
	}

	getNextSeedPos() {
		return drawSeeds(this.midX, this.midY, this.seeds, this.doSquareArrangement, true);
		//return createVector(this.midX + (fasterRandom(0, 40) - 20), this.midY + (fasterRandom(0, 40) - 20));
		//return createVector(this.midX, this.midY);
	}

	getLastSeedPos() {
		return drawSeeds(this.midX, this.midY, this.seeds, this.doSquareArrangement, false);
		//return createVector(this.midX + (fasterRandom(0, 40) - 20), this.midY + (fasterRandom(0, 40) - 20));
		//return createVector(this.midX, this.midY);
	}

	addSeed(seed) {
		this.seeds.push(seed);
		this.ghostSeeds = [];
	}
}

// fetches a network's .js file the first time it's chosen, and keeps it in
//   NN_BY_NAME -- a failed attempt is retried every second (the server may be
//   restarting), for up to LOAD_TIMEOUT_MS in all, before it gives up
async function loadNetwork(name) {
	const giveUpAtMs = Date.now() + LOAD_TIMEOUT_MS;
	while (NN_BY_NAME[name] === undefined) {
		try {
			const response = await fetch(NETWORK_FILES[name], {signal: AbortSignal.timeout(Math.max(1, giveUpAtMs - Date.now()))});
			if (!response.ok) {
				throw new Error(response.status + " " + response.statusText);
			}
			// the file is "const SOME_NAME = {...};", with JSON between the braces
			const text = await response.text();
			NN_BY_NAME[name] = decodeBinaryNN(JSON.parse(text.slice(text.indexOf("{"), text.lastIndexOf("}") + 1)));
		} catch (error) {
			if (Date.now() + 1000 > giveUpAtMs) {
				throw error;
			}
			await new Promise(resolve => setTimeout(resolve, 1000));
		}
	}
}

// shows the load-failed dialog, and resolves to true for Retry, or false for
//   Nevermind (or the Escape key)
function askToRetry(name, error) {
	const dialog = document.getElementById('load-failed');
	document.getElementById('load-failed-message').textContent =
		name + " didn't load from " + NETWORK_FILES[name] + " (" + error.message + "). Is the page's web server still running?";
	dialog.returnValue = '';
	dialog.showModal();
	return new Promise(resolve => dialog.addEventListener('close', () => resolve(dialog.returnValue == 'retry'), {once: true}));
}

async function changePlayer() {
	console.log('player changed');
	let namePair;
	let namePairRev;
	loadingNetwork = null;
	// change nothing until both players are chosen -- otherwise a computer
	//   player chosen first could start moving before the game begins
	const names = [playerSelect[0].selected(), playerSelect[1].selected()];
	if (names.includes('none')) {
		return;
	}
	// load the chosen networks first, while the current game goes on -- and
	//   if the choices change meanwhile, the newer call takes over
	const stale = () => names[0] != playerSelect[0].selected() || names[1] != playerSelect[1].selected();
	for (const name of names) {
		if (name == 'human') {
			continue;
		}
		loadingNetwork = name;
		try {
			await loadNetwork(name);
		} catch (error) {
			if (stale()) {
				return;
			}
			loadingNetwork = null;
			if (await askToRetry(name, error)) {
				changePlayer();
			} else {
				playerSelect.forEach(s => s.selected() == name && s.selected('none'));
			}
			return;
		}
	}
	if (stale()) {
		return;
	}
	loadingNetwork = null;
	for (let i = 0; i < 2; i++) {
		const selectedPlayer = playerSelect[i].selected();
		if (selectedPlayer == 'human') {
			ML_PLAYER_NN_BY_INDEX[i] = null;
		} else {
			ML_PLAYER_NN_BY_INDEX[i] = new NeuralNet(json = NN_BY_NAME[selectedPlayer]);
		}
		if (i == 0) {
			player0Label.innerHTML = selectedPlayer;
		} else {
			player1Label.innerHTML = selectedPlayer;
		}
		if (i == 0) {
			namePair = selectedPlayer;
			namePairRev = selectedPlayer;
		} else {
			namePair = namePair + ' vs ' + selectedPlayer;
			namePairRev = selectedPlayer + ' vs ' + namePair;
		}
	}
	// reset stats?  or load from local storage?
	loadNamePairStats();
	displayNamePairStats();

	// reset the game

	// pick a random player to start the game
	initialPlayerTurn = Math.round(fasterRandom(0, 1));

	// start the game
	restartGame();
}

function loadNamePairStats() {
	let selectedPlayer = [playerSelect[0].selected(), playerSelect[1].selected()];
	let namePair = selectedPlayer[0] + ' vs ' + selectedPlayer[1];
	if (getItem(namePair + ':wins:' + selectedPlayer[0]) === null) {
		namePair = selectedPlayer[1] + ' vs ' + selectedPlayer[0];
	}
	// store zeros if this is a new name pair
	if (getItem(namePair + ':wins:' + selectedPlayer[0]) === null) {
		for (let i = 0; i < 2; i++) {
			 statsWinsPlayer[i] = 0;
			 statsLossesPlayer[i] = 0;
			 statsDrawsPlayer[i] = 0;
			 statsWinMarginPlayer[i] = 0;
			 statsLossMarginPlayer[i] = 0;
		}
		storeNamePairStats();
	}
	for (let i = 0; i < 2; i++) {
		 statsWinsPlayer[i] = getItem(namePair + ':wins:' + selectedPlayer[i]);
		 statsLossesPlayer[i] = getItem(namePair + ':losses:' + selectedPlayer[i]);
		 statsDrawsPlayer[i] = getItem(namePair + ':draws:' + selectedPlayer[i]);
		 statsWinMarginPlayer[i] = getItem(namePair + ':totalWinMargin:' + selectedPlayer[i]);
		 statsLossMarginPlayer[i] = getItem(namePair + ':totalLossMargin:' + selectedPlayer[i]);
	}
}

function storeNamePairStats() {
	const selectedPlayer = [playerSelect[0].selected(), playerSelect[1].selected()];
	let namePair = selectedPlayer[0] + ' vs ' + selectedPlayer[1];
	if (getItem(namePair + ':wins:' + selectedPlayer[0]) === null) {
		namePair = selectedPlayer[1] + ' vs ' + selectedPlayer[0];
	}
	for (let i = 0; i < 2; i++) {
		storeItem(namePair + ':wins:' + selectedPlayer[i], statsWinsPlayer[i]);
		storeItem(namePair + ':losses:' + selectedPlayer[i], statsLossesPlayer[i]);
		storeItem(namePair + ':draws:' + selectedPlayer[i], statsDrawsPlayer[i]);
		storeItem(namePair + ':totalWinMargin:' + selectedPlayer[i], statsWinMarginPlayer[i]);
		storeItem(namePair + ':totalLossMargin:' + selectedPlayer[i], statsLossMarginPlayer[i]);
	}
}

// a count rounded to 2 significant digits, like "200 thousand" or "1.5 billion"
//   (rounded first, so 999,600 is "1 million", not "1000 thousand")
function roughCount(n) {
	const rounded = Number(n.toPrecision(2));
	for (const [size, name] of [[1e12, "trillion"], [1e9, "billion"], [1e6, "million"], [1e3, "thousand"]]) {
		if (rounded >= size) {
			return (rounded / size) + " " + name;
		}
	}
	return String(rounded);
}

// how the info panel shows a network's header keys (see nn_header() in
//   src/main-ml.rs), from the key's value, the network and its label: a line of text,
//   or null to hide it -- other keys are shown as they are, and "<count>@<average>"
//   values are split with countAt()
const countAt = v => v.split("@").map(Number);
const HEADER_LINES = {
	training_games_simulated: v => "training games simulated: " + roughCount(Number(v)),
	training_dataset_items: (v, nn) => "training dataset: " + roughCount(countAt(v)[1]) + " moves (" +
		nn.training_loops + " loops, " + countAt(v)[0] + " training passes)",
	move_evaluation_tie_outcome_weight: v => "ties counted as: " + (v == 1 ? "a win" : v == 0.5 ? "half a win" : v + " of a win"),
	average_lookahead_moves: v => "moves judged: " + roughCount(countAt(v)[0]) + ", looking ahead " + countAt(v)[1] +
		(countAt(v)[1] == 1 ? " move" : " moves") + " on average",
	training_hours: (v, nn, name) => {
		const factor = TRAINING_HOURS_FACTOR[NETWORK_FILES[name]];
		return "training time: " + (factor ? (v * factor).toFixed(1) + " hours (" +
			v.toFixed(1) + " hours after optimizations)" : v.toFixed(1) + " hours");
	},
	play_power: v => "play power: " + v + (v > 1 ? " (favors its top moves)" : ""),
	restored_from: () => null,
	benchmarks: () => null,
	git_commit: () => null,
	training_loops: () => null, // shown in the training dataset line
};

function displayNamePairStats() {
	const selectedPlayer = [playerSelect[0].selected(), playerSelect[1].selected()];
	const playerAdditionalFields = ["(human)","(human)"];
	for (let i = 0; i < 2; i++) {
		if (selectedPlayer[i] == "human") {
			continue;
		}
		const nn = NN_BY_NAME[selectedPlayer[i]];
		// the network's shape, and its parameters: each layer's neurons times
		//   (inputs + 1, for the bias), counting the input layer -- each is a
		//   JavaScript number (an f64) in memory, so 8 bytes
		const hiddenSizes = [...new Set(nn.hiddenLayers.map(layer => layer.neuronWeights.length))];
		const parameters = [nn.inputLayer, ...nn.hiddenLayers, nn.outputLayer].reduce(
			(sum, layer) => sum + layer.neuronWeights.length * (layer.neuronWeights[0].length + 1), 0);
		playerAdditionalFields[i] = nn.hiddenLayers.length + " hidden layers of " + hiddenSizes.join("/") + " neurons<br/>" +
			"parameters: " + roughCount(parameters) + " (f64, " + (parameters * 8 / 1e6).toFixed(1) + " MB)<br/>";
		for (k in nn) {
			if (["inputLayer","hiddenLayers","outputLayer"].indexOf(k) != -1) {
				continue;
			}
			const line = HEADER_LINES[k] ? HEADER_LINES[k](nn[k], nn, selectedPlayer[i]) : k.replaceAll("_", " ") + ": " + nn[k];
			if (line !== null) {
				playerAdditionalFields[i] += line + "<br/>";
			}
		}
	}
	// at least 1, so the percentages and margins are 0 (not NaN) before any games
	const totalGames = Math.max(1, statsWinsPlayer[0] + statsLossesPlayer[0] + statsDrawsPlayer[0]);
	let winPct = [];
	let lossPct = [];
	let tiePct = [];
	let winMargin = [];
	let lossMargin = [];
	for (let i = 0; i < 2; i++) {
		winPct[i] = roundToDecimalPlaces((statsWinsPlayer[i] * 100.00) / totalGames, 2);
		lossPct[i] = roundToDecimalPlaces((statsLossesPlayer[i] * 100.00) / totalGames, 2);
		tiePct[i] = roundToDecimalPlaces((statsDrawsPlayer[i] * 100.00) / totalGames, 2);
		winMargin[i] = roundToDecimalPlaces(statsWinMarginPlayer[i] / totalGames, 2);
		lossMargin[i] = roundToDecimalPlaces(statsLossMarginPlayer[i] / totalGames, 2);
	}
	// list the two players in name order, not board order, so a pair's stats
	//   look the same whichever side each player is on
	const order = selectedPlayer[0].localeCompare(selectedPlayer[1], undefined, {numeric: true}) <= 0 ? [0, 1] : [1, 0];
	let html = "<h3>" + selectedPlayer[order[0]] + " vs " + selectedPlayer[order[1]] + ":</h3>";
	for (const i of order) {
		html += selectedPlayer[i] + " W/L/T: " + statsWinsPlayer[i] + "/" + statsLossesPlayer[i] + "/" + statsDrawsPlayer[i] + " (" + winPct[i] + "%/" + lossPct[i] + "%/" + tiePct[i] + "%)<br/>" +
			selectedPlayer[i] + " avg win margin: " + winMargin[i] + "<br/>" +
			selectedPlayer[i] + " avg loss margin: " + lossMargin[i] + "<br/>";
	}
	for (const i of order) {
		html += "<br/><h3>" + selectedPlayer[i] + ":</h3>" + playerAdditionalFields[i];
	}
	namePairStatsOutputParagraph.html(html);
}

// sizes the board for the width it has (see BOARD_WIDTH_REM), and places the
//   pits on it -- the sizes are the 1100-pixel board's, times the page's rem
//   size over 16 pixels, and then times "shrink" (the fraction of the full
//   width it has room for), or its square root or 3/4 power
function layoutBoard() {
	const fullWidth = BOARD_WIDTH_REM * parseFloat(getComputedStyle(document.documentElement).fontSize);
	dispWidth = Math.min(fullWidth, document.getElementById('board').clientWidth);
	const unit = fullWidth / 1100;
	const shrink = dispWidth / fullWidth;
	seedScale = unit * Math.sqrt(shrink);
	seedSize = 16 * seedScale;
	dispHeight = 418 * unit * Math.pow(shrink, 0.75);
	roundRectRadius = dispWidth * 0.05;
	padding = 22 * unit * shrink;
	bankWidth = Math.max((dispWidth - padding * (pitsPerSide + 3)) / (pitsPerSide + 2), 6 * seedSize);
	pitWidth = (dispWidth - padding * (pitsPerSide + 3) - 2 * bankWidth) / pitsPerSide;
	pitHeight = (dispHeight - padding * 3) / 2;
	// the left bank, then the bottom row left to right, the right bank, and
	//   the top row right to left
	let pitX = padding;
	for (const pit of pits) {
		if (pit.isBank) {
			pit.place(pitX, padding, bankWidth, dispHeight - padding * 2);
		} else {
			pit.place(pitX, pit.playerIndex == 0 ? padding * 2 + pitHeight : padding, pitWidth, pitHeight);
		}
		pitX += pit.index == 0 ? padding + bankWidth : (pit.index <= pitsPerSide ? 1 : -1) * (padding + pitWidth);
	}
}

// makes #mancala as wide as the window, less a margin at each side (none in a
//   window up to 37.5rem, 600 pixels, wide), instead of the blog's narrower
//   column, the way the blog's Monty Hall page does: it's moved left from
//   where the column puts it -- the board then fits in that (see layoutBoard())
function fitWidth() {
	const mancala = document.getElementById('mancala');
	const margin = matchMedia('(max-width: 37.5rem)').matches ? 0 : 20;
	// where the column puts #mancala's left edge, measured before changing
	//   anything -- setting its margin to 0 first (as the Monty Hall page does)
	//   can make it stick out of the page for a moment, adding scrollbars that
	//   move the centered column, so the margin came out 7.5 pixels off
	const columnLeft = mancala.getBoundingClientRect().left - (parseFloat(mancala.style.marginLeft) || 0);
	mancala.style.width = (document.documentElement.clientWidth - 2 * margin) + 'px';
	mancala.style.marginLeft = (margin - columnLeft) + 'px';
}

function setup() {
	frameRate(ANIMATION_FPS);
	noStroke();
	const paletteSelect = document.getElementById('palette');
	for (const name in PALETTES) {
		paletteSelect.add(new Option(name));
	}
	paletteSelect.addEventListener('change', () => applyPalette(paletteSelect.value));
	// pits[0] is player 1's bank, 1-6 are player 0's pits, 7 is player 0's
	//   bank, and 8-13 are player 1's pits
	for (let i = 0; i < (pitsPerSide * 2) + 2; i++) {
		const isBank = i == 0 || i == pitsPerSide + 1;
		pits.push(new Pit(isBank ? 0 : INITIAL_SEEDS_IN_PIT, !isBank, i >= 1 && i <= pitsPerSide + 1 ? 0 : 1, isBank, i));
	}
	layoutBoard();
	// p5 puts the canvas in the #board element (see the end of this script)
	const canvasElement = createCanvas(dispWidth, dispHeight).elt;
	player0Label = document.createElement("h3");
	player1Label = document.createElement("h3");
	canvasElement.after(player0Label);
	canvasElement.before(player1Label);
	// lays the board out again whenever #board's width changes, like when the
	//   window is resized, or when a scrollbar appears after the page grows
	new ResizeObserver(() => {
		layoutBoard();
		if (width != dispWidth) {
			resizeCanvas(dispWidth, dispHeight);
		}
	}).observe(document.getElementById('board'));
	lastSeedInHandPos = createVector(0, 0);
	fpsParagraph = createElement('p').parent('stats');
	statusParagraph = createElement('p').parent('stats');
	namePairStatsOutputParagraph = createDiv().parent('stats');

	for (let i = 0; i < 2; i++) {
		playerSelect.push(createSelect().parent('player' + i + '-choice'));
		playerSelect[i].option('none');
		playerSelect[i].option('human');
		for (let nnName in NETWORK_FILES) {
			playerSelect[i].option(nnName);
		}
		playerSelect[i].selected('none');
		playerSelect[i].changed(changePlayer);
	}

	advanceBtn = createButton("(A)dvance").parent('controls');
	advanceBtn.mousePressed(advance);
	advanceBtn.elt.disabled = true;
	newGameBtn = createButton("New Game").parent('controls');
	newGameBtn.mousePressed(restartGame);
	newGameBtn.elt.disabled = true;
}

function keyPressed() {
	if (keyCode === 65 /* a */ && advanceBtn.elt.disabled === false) {
		advance();
	}
	if (keyCode === 67 /* c */) {
		const paletteChoice = document.getElementById('palette-choice');
		paletteChoice.hidden = !paletteChoice.hidden;
	}
}

//function beginNewMatchupFromCurrentRound() {
//	ML_PLAYER_NN_BY_INDEX[0] = tournamentCurrRound.splice(Math.floor(fasterRandom(0, tournamentCurrRound.length)), 1)[0];
//	ML_PLAYER_NN_BY_INDEX[1] = tournamentCurrRound.splice(Math.floor(fasterRandom(0, tournamentCurrRound.length)), 1)[0];
//	runningSimulation = false;
//	currentState == GAME_OVER;
//	SIMULATION_CTX.matchHasStarted = false;
//}

//function createRandomizedNN() {
//	return new NeuralNet(json = null, inputs = (pitsPerSide*2)+6, inputNeurons = (pitsPerSide*2)+6,
//		hiddenLayerNeurons = 4,// fasterRandom(100, 300),
//		hiddenLayers = 2,//fasterRandom(3, 8),
//		outputNeurons = pitsPerSide);
//}

function drawBoard() {
	noStroke();
	clear(); // transparent, so the page shows around the board's rounded corners
	// the board's outline is a diagonal gradient, lighter at the top left, and
	//   the board is inset by half its width so the canvas edge doesn't cut it off
	const edge = 4 * seedScale;
	const edgeGradient = drawingContext.createLinearGradient(0, 0, width, height);
	edgeGradient.addColorStop(0, palette.boardEdge[0]);
	edgeGradient.addColorStop(1, palette.boardEdge[1]);
	stroke(palette.boardEdge[0]);
	drawingContext.strokeStyle = edgeGradient;
	strokeWeight(edge);
	gradientRect(edge / 2, edge / 2, width - edge, height - edge, palette.board, roundRectRadius - edge / 2);
	noStroke();

	for (const pit of pits) {
		pit.draw();
		if (currentPlayerTurn < 0 && pit.isBank) {
			pit.drawSeedCount();
		}
	}
}

function shouldTurn(doSquareArrangement, i) {
	if (doSquareArrangement) {
		return [1,2,4,6,9,12,16,20,25,30,36,42,49,56,64,72,81].indexOf(i) > -1;
	} else {
		return [0,3,4,8,10,15,18,24,28,35,40,48,54,63,70,80,88,99].indexOf(i) > -1;
	}
}

function drawSeeds(atPosX, atPosY, seeds, doSquareArrangement, onlyGetNextPos = false) {
	let xPos = atPosX;
	let yPos = atPosY;
	let stepAngle = 0;
	let xStep = seedSize * cos(stepAngle);
	let yStep = seedSize * sin(stepAngle);
	let lastX = 0;
	let lastY = 0;
	for (let i = 0; i < seeds.length; i++) {
		if (!onlyGetNextPos) {
			drawSeed(xPos, yPos, seeds[i]);
		}
		lastX = xPos;
		lastY = yPos;
		//fill(0,0,0);
		//textSize(10);
		//textAlign(CENTER, CENTER);
		//text(""+i, xPos, yPos);
		const ithSqrt = Math.sqrt(i+1);
		// turn 1/4 turn on square numbered seeds
		//if (Math.floor(ithSqrt) == ithSqrt) {
		if (shouldTurn(doSquareArrangement, i)) {
			stepAngle += (PI/2);
			xStep = seedSize * cos(stepAngle);
			yStep = seedSize * sin(stepAngle);
		}
		xPos += xStep;
		yPos += yStep;
	}
	if (onlyGetNextPos) {
		return createVector(xPos, yPos);
	} else {
		return createVector(lastX, lastY);
	}
}

// draw the number of held seeds
function drawHand() {
	//cursor(HAND);
	//stroke(255,255,255,60);
	//fill(200,70,70,70);
	//textSize(100);
	//textAlign(CENTER, CENTER);
	//text('×', mouseX, mouseY);
	return drawSeeds(mouseX, mouseY, seedsInHand, true);
}

function printModelToScreen(neuralNetwork) {
	// output the neural network weights
	neuralNetwork.updateHashId();
	namePairStatsOutputParagraph.html("best nn model after " + tournamentsCompleted + " tournaments:" +
		"<br/>hashId: " + neuralNetwork.getHashId() +
		"<br/>generation: " + neuralNetwork.generation.toLocaleString() +
		"<br/>totalEntrants: " + totalEntrants.toLocaleString() +
		"<br/>hidden layers: " + neuralNetwork.hiddenLayers.length +
		"<br/>neurons per hidden layer: " + neuralNetwork.hiddenLayers[0].neurons.length +
		"<br/>gamesPlayed: " + neuralNetwork.gamesPlayed.toLocaleString() +
		"<br/>gamesWon: " + neuralNetwork.gamesWon.toLocaleString() + " (" + roundToDecimalPlaces((neuralNetwork.gamesWon * 100.0) / neuralNetwork.gamesPlayed, 3) + "%)" +
		"<br/>tournamentsWon: " + neuralNetwork.tournamentsWon.toLocaleString() +
		"<br/>tournamentsEntered: " + neuralNetwork.tournamentsEntered.toLocaleString() +
		"<br/>ancestorTournamentsEntered: " + neuralNetwork.ancestorTournamentsEntered.toLocaleString());
	const additionalJsonKeys = {
		'totalEntrants': totalEntrants,
		'gamesPlayed': neuralNetwork.gamesPlayed,
		'gamesWon': neuralNetwork.gamesWon,
		'tournamentsWon': neuralNetwork.tournamentsWon,
		'tournamentsEntered': neuralNetwork.tournamentsEntered,
		'ancestorTournamentsEntered': neuralNetwork.ancestorTournamentsEntered
	};
	namePairStatsOutputParagraph.html(namePairStatsOutputParagraph.html() +
		'<br/><br/>const BEST_NN_MODEL = ' + neuralNetwork.export_to_json(additionalJsonKeys) + ';');
	//if (tournamentsCompleted % 1 == 0) {
	//	//saveJSON(JSON.parse(), 'neural-network-bestGA-' + Math.round(Date.now()/1000.0) + '.json');
	//	save([namePairStatsOutputParagraph.html().split('<br/><br/>').at(-1)], 'neural-network-bestGA-' + Math.round(Date.now()/1000.0) + '.js');
	//}
}

function playerTurnIsOver() {
	currentState = WAITING_FOR_PLAYER;
	pits.forEach(p => p.ghostSeeds = []);
	// XOR with 1 to alternate between 1 and 0
	currentPlayerTurn = currentPlayerTurn ^ 1;
	// check end game: if the player has no pits with seeds,
	//   the other player captures all their pits' seeds
	let somePitHasSeeds = false;
	for (const pit of pits) {
		if (pit.playerIndex == currentPlayerTurn && !pit.isBank && pit.seeds.length > 0) {
			somePitHasSeeds = true;
			break;
		}
	}
	if (!somePitHasSeeds) {
		// if neither player has any seeds in their pits, the game is over
		let gameIsOver = true;
		for (const pit of pits) {
			if (!pit.isBank && pit.seeds.length > 0) {
				gameIsOver = false;
				break;
			}
		}
		if (gameIsOver) {
			currentState = GAME_OVER;
			currentPlayerTurn = -1;

			endGame();
			//if (!runningSimulation) {
			//	console.log("ERROR this should never happen, because we are only simulating games here");
			//	currentState = CANCEL_EVERYTHING;
			//	return;
			//}
		} else {
			currentState = PIECES_MOVING_TO_BANK;
			capturedPits = [];
			for (const pit of pits) {
				if (pit.playerIndex != currentPlayerTurn && !pit.isBank && pit.seeds.length > 0) {
					capturedPits.push(pit);
				}
			}
			// XOR with 1 to alternate between 1 and 0
			currentPlayerTurn = currentPlayerTurn ^ 1;
		}
	}
}

function endGame() {
	let scores = [0,0];
	pits.forEach(p => scores[p.playerIndex] += p.seeds.length);
	for (let i = 0; i < 2; i++) {
		statsWinsPlayer[i] += scores[i] > scores[i ^ 1] ? 1 : 0;
		statsLossesPlayer[i] +=  scores[i] < scores[i ^ 1] ? 1 : 0;
		statsDrawsPlayer[i] += scores[i] == scores[i ^ 1] ? 1 : 0;;
		statsWinMarginPlayer[i] += Math.max(scores[i] - scores[i ^ 1], 0);
		statsLossMarginPlayer[i] += Math.max(scores[i ^ 1] - scores[i], 0);
	}
	storeNamePairStats();
	displayNamePairStats();
	newGameBtn.elt.disabled = false;
}

function calcGamesPerSecond() {
	const msNow = Date.now();
	const msElapsed = msNow - speedTimeMsCounter;
	const gamesPerSecond = speedGamesCounter / (msElapsed / 1000.0);
	if (speedGamesCounter > 500) {
		speedGamesCounter = 0;
		speedTimeMsCounter = msNow;
	}
	return "" + roundToDecimalPlaces(gamesPerSecond, 2) + " games/sec"
}

// whose turn it is, like "top player's turn (level 6)", or the result once
//   the game is over -- the names come from the labels above and below the
//   board, which changePlayer() sets once both players are chosen
function turnText() {
	const names = [player0Label.textContent, player1Label.textContent];
	const side = (i) => (i == 0 ? "bottom" : "top") + " player";
	if (loadingNetwork !== null) {
		return "loading " + loadingNetwork + "...";
	}
	if (names[0] == "" || names[1] == "") {
		return "choose a player for each side";
	}
	if (currentPlayerTurn < 0) {
		const margin = pits[pitsPerSide + 1].seeds.length - pits[0].seeds.length;
		const winner = margin > 0 ? 0 : 1;
		return margin == 0 ? "game over: a tie" : "game over: " + side(winner) + " wins (" + names[winner] + ")";
	}
	return side(currentPlayerTurn) + "'s turn (" + names[currentPlayerTurn] + ")";
}

function draw() {
	if (currentState == CANCEL_EVERYTHING) {
		frameRate(STILL_FPS);
		if (!donePrintingCancelOutput) {
			statusParagraph.html("stopped");
			donePrintingCancelOutput = true;
		}
		return;
	}
	const turn = turnText();
	const turnElement = document.getElementById('turn');
	if (turnElement.textContent != turn) {
		turnElement.textContent = turn;
	}
	// with auto-play on, a computer player's chosen move goes ahead by itself
	//   after a pause, instead of waiting for Advance
	if (currentState == WAITING_FOR_ADVANCE && document.getElementById('auto-play').checked &&
			millis() - waitingForAdvanceSinceMs > AUTO_PLAY_DELAY_MS / computerSpeed()) {
		advance();
	}
	// only draw the board on rare occasions... perhaps instead we should
	//   just simulate 100 or 1000 games for every frame
	//if (drawDelayCounter++ > 10000) {
	//	drawDelayCounter = 0;
	//	statusParagraph.html("round of " + tournamentRoundStartingSize + " has " + tournamentCurrRound.length + " yet to play (" + calcGamesPerSecond() + ")");
	//	drawBoard();
	//	lastSeedInHandPos = drawHand();
	//}
	drawBoard();
	const lastSeedInHandPos = drawHand();
	if (currentState == PIECES_MOVING_FROM_HAND) {
		if (movingSeed === null) {
			if (seedsInHand.length > 0) {
				const destinationPitIndex = destinationPitIndexes.shift();
				const destinationPos = pits[destinationPitIndex].getNextSeedPos();
				movingSeed = new SeedMovement(lastSeedInHandPos, destinationPos, seedsInHand.pop(), destinationPitIndex);
			} else {
				playerTurnIsOver();
			}
		}
		if (movingSeed !== null) {
			const doneMoving = movingSeed.updateAndDraw();
			if (doneMoving) {
				const destPit = pits[movingSeed.destinationPitIndex];
				destPit.addSeed(movingSeed.seed);
				movingSeed = null;
				// if this moved seed was the last seed in the hand,
				//   check if the destination pit is owned by the
				//   moving player and has only 1 seed.  if so, then
				//   that player captures that seed and all the seeds
				//   in the opposite pit.
				if (seedsInHand.length === 0 && destPit.playerIndex == currentPlayerTurn) {
					// if the last seed is placed in the player's bank, that
					//   player gets another turn
					if (destPit.isBank) {
						// switch player here, then immediately switch again
						//   in playerTurnIsOver() -- this is needed in case
						//   the player ends in their bank but has no remaining
						//   seeds (playerTurnIsOver() will end the game)
						currentPlayerTurn = currentPlayerTurn ^ 1;
						playerTurnIsOver();
					} else if (destPit.seeds.length === 1) {
						capturedPits = [destPit];
						const rightHandBankIndex = pitsPerSide + 1;
						// if the pit index is less than the midpoint of the pits array, it's
						//   in the bottom row
						if (destPit.index < pits.length / 2) {
							const distToMidBank = rightHandBankIndex - destPit.index;
							const oppositePitIndex = rightHandBankIndex + distToMidBank;
							capturedPits.push(pits[oppositePitIndex]);
						} else {
							const distToMidBank = destPit.index - rightHandBankIndex;
							const oppositePitIndex = rightHandBankIndex - distToMidBank;
							capturedPits.push(pits[oppositePitIndex]);
						}
						currentState = PIECES_MOVING_TO_BANK;
					}
				}
			}
		}
	} else if (currentState == PIECES_MOVING_TO_BANK) {
		// similar to "moving from hand" state
		const destBankPitIndex = currentPlayerTurn == 1 ? 0 : pitsPerSide + 1;
		if (movingSeed === null) {
			if (capturedPits.length > 0 && capturedPits[0].seeds.length > 0) {
				const startPos = capturedPits[0].getLastSeedPos();
				const destinationPos = pits[destBankPitIndex].getNextSeedPos();
				movingSeed = new SeedMovement(startPos, destinationPos, capturedPits[0].seeds.pop(), destBankPitIndex);
			} else if (capturedPits.length > 1 && capturedPits[1].seeds.length > 0) {
				capturedPits.shift();
			} else {
				playerTurnIsOver();
			}
		}
		if (movingSeed !== null) {
			const doneMoving = movingSeed.updateAndDraw();
			if (doneMoving) {
				const destPit = pits[movingSeed.destinationPitIndex];
				destPit.addSeed(movingSeed.seed);
				movingSeed = null;
			}
		}
	} else if (currentState == WAITING_FOR_PLAYER && ML_PLAYER_NN_BY_INDEX[currentPlayerTurn] !== null && !waitingToBegin) {
		//playAITurnOrStartTraining();
		playAITurn();
	//} else if (currentState == GAME_OVER && runningSimulation) {
	//	playAITurnOrStartTraining();
	}
	//if (fasterRandom(0,10) < 1.0) {
	//	const fpsTimeEpochMs = Date.now();
	//	if (fpsTimeEpochMs - fpsLastTime > 1000) {
	//		fpsLastTime = fpsTimeEpochMs;
	//		fpsParagraph.html(round(frameRate()));
	//	}
	//}
}

function selectPitForPlay(pit) {
	pit.ghostSeeds = [...pit.seeds];
	seedsInHand = pit.seeds;
	pit.seeds = [];
	currentState = WAITING_FOR_ADVANCE;
	waitingForAdvanceSinceMs = millis();
	advanceBtn.elt.disabled = false;
	destinationPitIndexes = [];
	let pitCursor = pit.index;
	for (let i = 0; i < seedsInHand.length; i++) {
		pitCursor += 1;
		if (pitCursor >= pits.length) {
			pitCursor = 0;
		}
		if (pits[pitCursor].isBank && pits[pitCursor].playerIndex != currentPlayerTurn) {
			i -= 1; // re-do this seed if we have to skip the other player's bank
			continue;
		}
		destinationPitIndexes.push(pitCursor);
	}
}

function advance() {
	if (currentState == GAME_OVER) {
		return;
	}
	// "Begin Game" lets the computer player that moves first choose its move
	if (waitingToBegin) {
		waitingToBegin = false;
		advanceBtn.elt.disabled = true;
		advanceBtn.html("(A)dvance");
		return;
	}
	if (currentState == WAITING_FOR_PLAYER && ML_PLAYER_NN_BY_INDEX[currentPlayerTurn] === null) {
		return;
	}
	pits.forEach(p => p.annotation = null);
	currentState = PIECES_MOVING_FROM_HAND;
	advanceBtn.elt.disabled = true;
	advanceBtn.html("(A)dvance");
}

// 0 13 12 11 10  9  8
//    1  2  3  4  5  6  7
const TOTAL_SEEDS_OVERALL = INITIAL_SEEDS_IN_PIT * pitsPerSide * 2;
function getNNInputs() {
	// ensure inputs are normalized from 0.0-1.0 (where we divide the number of seeds per pit by 48, the overall number of seeds)
	let inputs = pits.map((pit) => pit.seeds.length / TOTAL_SEEDS_OVERALL);
	// if currentPlayerTurn == 1, we need to swap the inputs around so player
	//   1 gets the same inputs that player 0 would get
	if (currentPlayerTurn == 1) {
		// start with the opponent's bank
		let swappedInputs = [inputs[pitsPerSide+1]];
		// then do own pits
		// use strange "spread syntax" to concat the slice onto the end of the existing array
		swappedInputs.push(...inputs.slice(pitsPerSide+2, pitsPerSide+pitsPerSide+2));
		// then do own bank
		swappedInputs.push(inputs[0]);
		// finally, do oppoent's pits
		swappedInputs.push(...inputs.slice(1, pitsPerSide+1));
		inputs = swappedInputs;
	}
	// also add inputs for each player's total number of seeds
	playerSeeds = [0, 0];
	pits.forEach((pit) => playerSeeds[pit.playerIndex] += pit.seeds.length);
	// XOR with currentPlayerTurn to swap 0 and 1 if currentPlayerTurn == 1
	inputs.push(playerSeeds[0 ^ currentPlayerTurn] / TOTAL_SEEDS_OVERALL);
	inputs.push(playerSeeds[1 ^ currentPlayerTurn] / TOTAL_SEEDS_OVERALL);
	// also add inputs for each player's total number of non-bank seeds
	playerNonBankSeeds = [0, 0];
	pits.forEach((pit) => playerNonBankSeeds[pit.playerIndex] += pit.isBank ? 0 : pit.seeds.length);
	inputs.push(playerNonBankSeeds[0 ^ currentPlayerTurn] / TOTAL_SEEDS_OVERALL);
	inputs.push(playerNonBankSeeds[1 ^ currentPlayerTurn] / TOTAL_SEEDS_OVERALL);
	return inputs;
}

/*
function playAITurnOrStartTraining() {
	// if training this AI player, simulate the rest of the game
	//   based on selecting each valid pit
	if (!runningSimulation && currentPlayerTurn >= 0) {//TRAIN_ML_PLAYER_INDEXES.indexOf(currentPlayerTurn) > -1) {

		// start a new simulated game
		if (SIMULATION_CTX.matchHasStarted == false) {
			SIMULATION_CTX.ownBank = pits.filter((p) => p.playerIndex == 0 && p.isBank)[0];
			SIMULATION_CTX.oppBank = pits.filter((p) => p.playerIndex == 1 && p.isBank)[0];
			SIMULATION_CTX.gamesPlayed = 0.0;
			SIMULATION_CTX.idxZeroNetGamesWon = 0.0;
			SIMULATION_CTX.initialPlayerTurn = 0; // the NNs assigned to player 0 and 1 are random, so we can always do 0 here (then alternate for the rest of the match)
			runningSimulation = true;
			currentState = GAME_OVER; // set runningSimulation AND GAME_OVER to kick off the simulations below
			return;
		}

		// once we get to this point, we advance through tournament:
		// - play each pair in tournamentCurrRound, and advance winner to tournamentNextRound
		// - after tournamentCurrRound is empty, set tournamentNextRound->tournamentCurrRound
		// - once tournamentCurrRound contains only 4 entrants, copy to tournamentBest
		// - once tournamentNextRound has 1 entrant, output that entrant to the screen
		// - to start new tournament, use tournamentBest, spawn more random entrants, then shuffle them all

		// move winner to next round of tournament
		if (SIMULATION_CTX.idxZeroNetGamesWon > 0) {
			if (logMatchupsAndResults) {
				console.log("[" + ML_PLAYER_NN_BY_INDEX[0].getHashId() + "] wins");
			}
			tournamentNextRound.push(ML_PLAYER_NN_BY_INDEX[0]);
		} else if (SIMULATION_CTX.idxZeroNetGamesWon < 0) {
			tournamentNextRound.push(ML_PLAYER_NN_BY_INDEX[1]);
			if (logMatchupsAndResults) {
				console.log("[" + ML_PLAYER_NN_BY_INDEX[1].getHashId() + "] wins");
			}
		} else {
			console.log("ERROR: two contentestants have won an equal number of games, which should be impossible");
			currentState = CANCEL_EVERYTHING;
			return;
		}

		// the current round of the tournament has entrants yet to play
		if (tournamentCurrRound.length > 0) {
			beginNewMatchupFromCurrentRound();

		// the current round of the tournament is done
		} else {
			console.log("the round is complete");
			// the entire tournament is done
			if (tournamentNextRound.length == 1) {
				console.log("the tournament is complete");
				tournamentsCompleted += 1;
				tournamentNextRound[0].tournamentsWon += 1;
				totalEntrants += tournamentEntrants;
				printModelToScreen(tournamentNextRound[0]);
				// optionally stop after some number of tournaments
				if (tournamentsCompleted >= numberOfTournamentsToRun) {
					currentState = CANCEL_EVERYTHING;
					console.log("completed " + tournamentsCompleted + " tournaments");
					return;
				}
				// re-populate the entrants and start the next tournament
				tournamentNextRound = [];
				tournamentCurrRound = [];
				for (const finalist of tournamentBest) {
					populateCurrRoundBasedOnNN(finalist);
				}
				populateCurrRoundWithRandomNNs();
				tournamentRoundStartingSize = tournamentCurrRound.length;
				tournamentEntrants = tournamentRoundStartingSize;
				beginNewMatchupFromCurrentRound();


			// proceed to the next round
			} else if (tournamentNextRound.length > 1) {
				console.log("starting next round with " + tournamentNextRound.length + " entrants remaining");
				tournamentCurrRound = tournamentNextRound;
				tournamentNextRound = [];
				// save finalists if we have reached that point
				if (tournamentCurrRound.length == tournamentFinalistsToKeep) {
					tournamentBest = [];
					tournamentCurrRound.forEach(v => tournamentBest.push(v));
				}
				// somehow reset stuff to begin next round
				tournamentRoundStartingSize = tournamentCurrRound.length;
				beginNewMatchupFromCurrentRound();

			} else if (tournamentNextRound.length == 0) {
				console.log("ERROR: tournamentNextRound has 0 entrants, which should be impossible");
				currentState = CANCEL_EVERYTHING;
				return;
			}
		}

	} else if (runningSimulation && currentState == GAME_OVER) {
		runningSimulation = false;
		// if a simulated game has ended, track the result and restore the state
		if (SIMULATION_CTX.matchHasStarted) {
			SIMULATION_CTX.gamesPlayed += 1.0;
			ML_PLAYER_NN_BY_INDEX[0].gamesPlayed += 1;
			ML_PLAYER_NN_BY_INDEX[1].gamesPlayed += 1;
			speedGamesCounter += 1;
			//console.log("gamesPlayed=" + SIMULATION_CTX.gamesPlayed);
			if (SIMULATION_CTX.ownBank.seeds.length > SIMULATION_CTX.oppBank.seeds.length) {
				SIMULATION_CTX.idxZeroNetGamesWon += 1.0;
				ML_PLAYER_NN_BY_INDEX[0].gamesWon += 1;
			} else if (SIMULATION_CTX.ownBank.seeds.length < SIMULATION_CTX.oppBank.seeds.length) {
				SIMULATION_CTX.idxZeroNetGamesWon -= 1.0;
				ML_PLAYER_NN_BY_INDEX[1].gamesWon += 1;
			// for a tie, re-play the entire game because we need to have an odd number of non-ties
			} else {
				//console.log("tie! re-playing this game");
				SIMULATION_CTX.gamesPlayed -= 1.0;
				ML_PLAYER_NN_BY_INDEX[0].gamesPlayed -= 1;
				ML_PLAYER_NN_BY_INDEX[1].gamesPlayed -= 1;
			}
			// simulate a bunch of games where the next pit is selected
			if (SIMULATION_CTX.gamesPlayed >= gamesToSimulatePerMatchup) {
				if (logMatchupsAndResults) {
					console.log("done simulating " + SIMULATION_CTX.gamesPlayed + " games, idxZeroNetGamesWon=[" + SIMULATION_CTX.idxZeroNetGamesWon + "]");
				}
			}
		// for the initial state, just start the match (match = set of games between the same opponents)
		} else {
			SIMULATION_CTX.matchHasStarted = true;
			if (logMatchupsAndResults) {
				console.log("starting a match between [" + ML_PLAYER_NN_BY_INDEX[0].getHashId() + "] and [" + ML_PLAYER_NN_BY_INDEX[1].getHashId() + "]");
			}
		}
		// restore intial game state
		restartGame();
		// simulate the game again
		if (SIMULATION_CTX.gamesPlayed < gamesToSimulatePerMatchup &&
				Math.abs(SIMULATION_CTX.idxZeroNetGamesWon) < (gamesToSimulatePerMatchup - SIMULATION_CTX.gamesPlayed)) { // if one player is ahead by more than the number of games remaining, this matchup can be ended without playing all the games
			runningSimulation = true;
			playAITurn();
			while (currentState != GAME_OVER) {
				draw();
			}
			// return control to the main thread here, after simulating
			//   this game

		// if we are done simulating games for this pair, reset these things
		//   to trigger the simulations for the next pair, but DO NOT
		//   set matchHasStarted = false here, or else we'll
		//   keep simulating these two opponets forever -- set that after playing
		//   the next move
		} else {
			currentState = WAITING_FOR_PLAYER;
			runningSimulation = false;
		}

	// when simulating games, use the board state to select a pit for play
	} else {
		playAITurn();
	}
}
*/

const MOVE_SELECT_EPSILON = 0.001; // one tenth of one percent chance to pick the move (assuming all outputs sum to ~1.0)
function playAITurn() {
	const ai = ML_PLAYER_NN_BY_INDEX[currentPlayerTurn];
	const selectedPitIndexOffset = getPitIndexForNeuralNetworkOutputIndex(0);
	const inputs = getNNInputs();
	// we don't want to get stuck here, so:
	// - replace any output less than some >0 epsilon with epsilon (including any negatives)
	// - replace any output for a pit with 0 seeds with 0
	const outputs = ai.process_input(inputs).map((val,idx) => pits[idx+selectedPitIndexOffset].seeds.length > 0 ? Math.max(MOVE_SELECT_EPSILON, val) : 0.0);
	//if (currentState == ADJUSTING_NEURAL_NETWORK_WEIGHTS) {
	//	console.log("nn outputs are [" + outputs.map((v) => roundToDecimalPlaces(v, 4)) + "]...");
	//}
	// each move's weight is its output raised to the network's play power,
	//   floored at the epsilon again, like the Rust programs (a power above 1
	//   favors the network's top moves) -- the pits still show the outputs
	const weights = outputs.map((val) => val > 0 ? Math.max(MOVE_SELECT_EPSILON, Math.pow(val, ai.playPower || 1)) : 0.0);
	// we use each move's probability as the chance to pick that move...
	//   but the probabilities don't necessarily add up to 1.0
	const probSum = weights.reduce((acc,val) => acc + val);
	const randVal = fasterRandom(MOVE_SELECT_EPSILON, probSum);
	let randReachSum = 0.0;
	let selectedPitIndex = 0;
	for (; selectedPitIndex < weights.length; selectedPitIndex++) {
		randReachSum += weights[selectedPitIndex];
		if (randReachSum >= randVal) {
			break;
		}
	}
	outputs.forEach((val,idx) => {
		//console.log('idx:' + idx + " -> " + val);
		pits[idx+selectedPitIndexOffset].annotation = (selectedPitIndex == idx ? "x" : "") + roundToDecimalPlaces(val, 3);
	});
	//console.log("nn outputs are [" + outputs.map((v,idx) => selectedPitIndex == idx ? "-->" + roundToDecimalPlaces(v, 4) : roundToDecimalPlaces(v, 4)) + "]");
	selectPitForPlay(pits[selectedPitIndex + selectedPitIndexOffset]);
}

// player 0 -> ith pit + 1
// player 1 -> ith pit + 8
function getPitIndexForNeuralNetworkOutputIndex(outputIndex) {
	return outputIndex + 1 + (currentPlayerTurn * (pitsPerSide + 1));
}

function roundToDecimalPlaces(value, decimals) {
	const tenPow = Math.pow(10.0, decimals);
	return Math.round(value * tenPow) / tenPow;
}

function restartGame() {
	for (const pit of pits) {
		if (pit.isBank) {
			pit.resetWithNewSeeds(0);
		} else {
			pit.resetWithNewSeeds(INITIAL_SEEDS_IN_PIT);
		}
	}

	// drop anything left from a move in progress (like a computer player's
	//   seeds in hand, waiting for Advance), so it isn't carried into the new game
	seedsInHand = [];
	destinationPitIndexes = [];
	capturedPits = [];
	movingSeed = null;
	pits.forEach(p => p.annotation = null);

	initialPlayerTurn ^= 1; // XOR with 1 to alternate between 1 and 0
	currentPlayerTurn = initialPlayerTurn;
	currentState = WAITING_FOR_PLAYER;
	newGameBtn.elt.disabled = true;
	// a computer player that moves first waits for "Begin Game" before choosing its move
	waitingToBegin = ML_PLAYER_NN_BY_INDEX[currentPlayerTurn] !== null;
	advanceBtn.elt.disabled = !waitingToBegin;
	advanceBtn.html(waitingToBegin ? "(A) Begin Game" : "(A)dvance");
}

function mouseClicked() {
	// p5 sees clicks anywhere on the page, so a click in a dialog could
	//   otherwise land on a pit under it
	if (document.querySelector('dialog[open]')) {
		return;
	}
	if (currentState == WAITING_FOR_PLAYER) {
		for (const pit of pits) {
			if (pit.wasClicked(mouseX, mouseY)) {
				pit.ghostSeeds = [...pit.seeds];
				seedsInHand = pit.seeds;
				pit.seeds = [];
				currentState = PIECES_MOVING_FROM_HAND;
				frameRate(ANIMATION_FPS);
				destinationPitIndexes = [];
				let pitCursor = pit.index;
				for (let i = 0; i < seedsInHand.length; i++) {
					pitCursor += 1;
					if (pitCursor >= pits.length) {
						pitCursor = 0;
					}
					if (pits[pitCursor].isBank && pits[pitCursor].playerIndex != currentPlayerTurn) {
						i -= 1; // re-do this seed if we have to skip the other player's bank
						continue;
					}
					destinationPitIndexes.push(pitCursor);
				}
				break;
			}
		}
	}
}

// starts p5 in global mode (as it would start by itself when the page
//   loads), with its canvas in the #board element -- otherwise it would go in
//   the page's first <main> element, which on the blog is the blog's -- p5
//   copies its properties to window in global mode, and its own start-up
//   check (when the page loads) warns that p5 was loaded twice if it finds
//   window._setupDone, which only that check reads, so it's deleted
new p5(undefined, 'board');
delete window._setupDone;
// sizes #mancala once it's on the page, and again whenever the window's
//   width changes, or a scrollbar appears (which changes the root element's size)
document.addEventListener('DOMContentLoaded', () => new ResizeObserver(fitWidth).observe(document.documentElement));
</script>

<div id="mancala">
	<div class="title">
		<h1>Mancala</h1>
		<p class="subtitle">Kalah rules, played by neural networks</p>
	</div>
	<!-- p5 puts the canvas in this element, and setup() puts the player names above and below it -->
	<div id="board"></div>
	<!-- draw() keeps this up to date with whose turn it is -->
	<p id="turn"></p>
	<!-- setup() adds the player dropdowns to the labels, and the buttons after them -->
	<div id="controls">
		<button id="help-button" title="What is this page?" onclick="document.getElementById('help').showModal()">?</button>
		<label id="player0-choice">player 0 (bottom)</label>
		<label id="player1-choice">player 1 (top)</label>
	</div>
	<div id="options">
		<label class="switch"><input type="checkbox" id="auto-play">Auto-play computer moves</label>
		<label>Play speed
			<select id="play-speed">
				<option>0.5x</option>
				<option selected>1x</option>
				<option>2x</option>
				<option>10x</option>
			</select>
		</label>
		<!-- the C key shows and hides this -->
		<label id="palette-choice" hidden>Colors <select id="palette"></select></label>
	</div>
	<section id="stats"></section>
	<p class="credit">For what it's worth, this page was first written by human hand (me, Phil) in 2024, including the board design, seed placement within the pits, seed movement, player selection, and player (human/model) win/loss/tie stats. It was pushed across the finish line in 2026 after Claude Code with Opus 5.5 was made available.</p>
	<!-- the ? button opens this, and Close or the Escape key closes it -->
	<dialog id="help">
		<h2>Mancala</h2>
		<p>Play mancala against a neural network, or watch two networks play each other. Each "level" network learned the game by playing itself, until it beat every level before it in about 2 out of 3 games.</p>
		<p>Choose a player for each side to start. On your turn, click one of your pits. A computer player's move waits for Advance (or the A key), unless auto-play is on.</p>
		<form method="dialog"><button>Close</button></form>
	</dialog>
	<!-- changePlayer() opens this when a network's file doesn't load -->
	<dialog id="load-failed">
		<h2>The model didn't load</h2>
		<p id="load-failed-message"></p>
		<form method="dialog"><button value="nevermind" class="secondary">Nevermind, I'll use a different model</button> <button value="retry" autofocus>Retry</button></form>
	</dialog>
</div>