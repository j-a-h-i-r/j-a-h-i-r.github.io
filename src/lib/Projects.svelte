<div class="project">
	<div>
		<p>
			I’m building <a href="https://daam.deals">daam.deals</a> to help shoppers in Bangladesh compare
			prices across stores and spot genuine price drops.
		</p>
		<p>
			The tricky part is knowing when two shops sell the same phone. We use language models to
			extract specs and match listings. A separate AI reviewer checks each match, so storage
			options stay together while the Pro model gets its own page.
		</p>
	</div>
	<a class="preview" href="https://daam.deals">
		<div>
			<small>daam.deals · Example price drop</small>
			<strong>Xiaomi Redmi Note 14</strong>
			<span>8 GB RAM · 256 GB storage</span>
			<b>৳20,999</b> <s>৳25,999</s> <em>↓&nbsp;19%</em>
			<svg viewBox="0 0 270 42" aria-hidden="true">
				<path d="M0 5H188V34H266" stroke="currentColor" fill="none" stroke-width="2.5" />
				<circle cx="266" cy="34" r="4" fill="currentColor" />
			</svg>
		</div>
	</a>
</div>

<style>
	.project {
		display: grid;
		grid-template-columns: 1fr minmax(18rem, 40%);
		align-items: center;
		gap: 6%;
	}
	.preview {
		padding: 1.25rem;
		background: var(--rule);
		border-radius: 6px;
	}
	.preview div {
		padding: 1rem;
		background: #fff;
		color: #192333;
		border-radius: 4px;
		box-shadow: 0 2px 6px #0001;
	}
	small,
	em,
	svg {
		color: #06745b;
	}
	strong,
	span {
		display: block;
	}
	strong {
		margin-top: 0.75rem;
	}
	span,
	s,
	em {
		font-size: 0.875rem;
		font-style: normal;
	}
	span,
	s {
		color: #596372;
	}
	span {
		margin-bottom: 0.75rem;
	}
	b {
		font-size: 1.25rem;
	}
	s,
	em {
		margin-left: 0.5rem;
	}
	svg {
		margin-top: 0.75rem;
	}
	@media (max-width: 720px) {
		.project {
			grid-template-columns: 1fr;
			gap: 1.25rem;
		}
		.preview {
			width: min(100%, 22rem);
		}
	}
</style>
