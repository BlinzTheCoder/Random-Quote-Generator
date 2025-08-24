<script>
	const quotes = [
		{
			quote: 'The only way to do great work is to love what you do.',
			quotist: 'Steve Jobs'
		},
		{
			quote: "Life is what happens when you're busy making other plans.",
			quotist: 'John Lennon'
		},
		{
			quote: 'Do not pray for an easy life, pray for the strength to endure a difficult one.',
			quotist: 'Bruce Lee'
		},
		{
			quote:
				'Success is not final, failure is not fatal: It is the courage to continue that counts.',
			quotist: 'Winston Churchill'
		},
		{
			quote: 'In the middle of every difficulty lies opportunity.',
			quotist: 'Albert Einstein'
		},
		{
			quote: 'Be yourself; everyone else is already taken.',
			quotist: 'Oscar Wilde'
		},
		{
			quote: 'The journey of a thousand miles begins with one step.',
			quotist: 'Lao Tzu'
		},
		{
			quote: 'What we think, we become.',
			quotist: 'Buddha'
		},
		{
			quote: "You miss 100% of the shots you don't take.",
			quotist: 'Wayne Gretzky'
		},
		{
			quote: 'The best revenge is massive success.',
			quotist: 'Frank Sinatra'
		},
		{
			quote: 'It does not matter how slowly you go as long as you do not stop.',
			quotist: 'Confucius'
		},
		{
			quote: "Don't watch the clock; do what it does. Keep going.",
			quotist: 'Sam Levenson'
		},
		{
			quote: 'Creativity is intelligence having fun.',
			quotist: 'Albert Einstein'
		},
		{
			quote: 'Happiness is not something ready made. It comes from your own actions.',
			quotist: 'Dalai Lama'
		},
		{
			quote: 'Do one thing every day that scares you.',
			quotist: 'Eleanor Roosevelt'
		}
	];

	let current = quotes[Math.floor(Math.random() * quotes.length)];

	function newQuote() {
		current = quotes[Math.floor(Math.random() * quotes.length)];
	}
</script>

<main>
	<div id="header">
		<h1>Random Quote Generator</h1>
	</div>

	<div id="quote">
		<p>"{current.quote}"</p>
		<p>- {current.quotist}</p>
	</div>

	<div id="button">
		<button onclick={newQuote}>New Quote</button>
	</div>
</main>

<style>
:global(body) {
	margin: 0;
	background: black;
	color: white;
	font-family: sans-serif;
	display: flex;
	justify-content: center;
	align-items: center;
	height: 100vh;
}

#header, #quote, #button {
	margin: 1rem;
	text-align: center;
}

#quote p {
	margin: 0.5rem 0;
	font-size: 1.2rem;
}

button {
	background: white;
	color: black;
	border: none;
	padding: 0.5rem 1rem;
	font-size: 1rem;
	cursor: pointer;
	border-radius: 4px;
	transition: all 0.2s ease-in-out;
}

button:hover {
	background: #ddd;
	scale: 1.05;
}

::selection {
	background: #555;
	color: white;
}
</style>