<script lang="ts">
	import { getResetClock } from './ResetClock.js';

	const clock = getResetClock();
	let {
		targetTime,
		soonTime = 300000,
		numbersShown = 3,
		triggerReload = false,
		add,
		duration = [0, 0]
	}: {
		targetTime: number;
		soonTime?: number;
		numbersShown?: number;
		triggerReload?: boolean;
		add?: string;
		duration?: [number, number];
	} = $props();

	let difference = $derived(targetTime - clock.now);
	let isSoon = $derived(difference < soonTime && difference > 0);
	let isActive = $derived(
		difference < 0 && Math.abs(difference) < duration[0] * 3600000 + duration[1] * 60000
	);
	let numbersShownDynamic = $derived.by(() => {
		if (triggerReload) return numbersShown;
		if (!isSoon && !isActive) return 3;
		return duration[0] > 0 ? 3 : 2;
	});
	let formattedTime = $derived(formatTime(difference, numbersShownDynamic));
	let timeUnits = $derived(getTimeUnitsToShow(numbersShownDynamic, formattedTime));

	$effect(() => {
		if (triggerReload && difference < 0 && !clock.reloading) {
			clock.reloading = true;
			window.location.href = window.location.pathname;
		}
	});

	function getTimeUnitsToShow(mode: number, time: ReturnType<typeof formatTime>) {
		// Return the time units enabled for this timer mode.
		const units: { name: string; value: string }[] = [];
		if (mode >= 4) units.push({ name: 'days', value: time.days });
		if (mode >= 3) units.push({ name: 'hours', value: time.hours });
		if (mode >= 2) units.push({ name: 'minutes', value: time.minutes });
		units.push({ name: 'seconds', value: time.seconds });
		return units;
	}

	function getDigits(value: string) {
		const digits = [...value];
		return digits.map((digit, index) => ({
			value: digit,
			place: digits.length - index - 1
		}));
	}

	function formatTime(milliseconds: number, mode: number) {
		// Format a time difference into padded display units.
		const totalSeconds = Math.floor(Math.abs(milliseconds) / 1000);
		let days = 0,
			hours = 0,
			minutes = 0,
			seconds = 0;
		// Time formatting logic continues below

		switch (mode) {
			case 4: // DAYS
				days = Math.floor(totalSeconds / 86400);
				hours = Math.floor((totalSeconds % 86400) / 3600);
				minutes = Math.floor((totalSeconds % 3600) / 60);
				seconds = totalSeconds % 60;
				break;
			case 3: // HOURS
				hours = Math.floor(totalSeconds / 3600);
				minutes = Math.floor((totalSeconds % 3600) / 60);
				seconds = totalSeconds % 60;
				break;
			case 2: // MINUTES
				minutes = Math.floor(totalSeconds / 60);
				seconds = totalSeconds % 60;
				break;
			case 1: // SECONDS
				seconds = totalSeconds;
				break;
		}

		return {
			days: days.toString().padStart(2, '0'),
			hours: hours.toString().padStart(2, '0'),
			minutes: minutes.toString().padStart(2, '0'),
			seconds: seconds.toString().padStart(2, '0')
		};
	}
</script>

<div
	class={[
		'flex flex-col items-end',
		{
			'text-green-500': isActive,
			'text-yellow-500': isSoon,
			muted: !isActive && !isSoon && !triggerReload
		}
	]}
>
	{#if targetTime > 0}
		<div class="timer flex items-center gap-1.5">
			<div class="flex items-center gap-0.5">
				<div class="flex items-center">
					{#each timeUnits as unit (unit.name)}
						{#each getDigits(unit.value) as digit (digit.place)}
							<div>{digit.value}</div>
						{/each}
						{#if unit.name !== 'seconds'}
							<div>:</div>
						{/if}
					{/each}
				</div>
				{#if (duration[0] > 0 || duration[1] > 0) && isActive}
					<div>/</div>
					<div class="flex items-center">
						{#if duration[0] > 0}
							<div>
								{duration[0].toString().padStart(2, '0')}
							</div>
							<div>:</div>
						{/if}
						<div>
							{duration[1].toString().padStart(2, '0')}
						</div>
						<div>:</div>
						<div>00</div>
					</div>
				{/if}
			</div>
		</div>
		{#if add}
			<span>{add}</span>
		{/if}
	{/if}
</div>

<style>
	.muted {
		color: var(--foreground-muted);
	}
</style>
