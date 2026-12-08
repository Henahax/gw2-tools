<script lang="ts">
	import { ResetTask, ResetCategory, ResetInterval } from '#lib/reset/Reset.svelte.js';
	import Task from './Task.svelte';

	let {
		interval,
		category
	}: {
		category: ResetCategory;
		interval: ResetInterval;
	} = $props();

	let displayedTasks = $derived(category.tasks.filter((task: ResetTask) => task.display === true));
	let checkedDisplayedTasks = $derived(
		displayedTasks.filter((task: ResetTask) => task.checked === true)
	);
	let allDisplayedTasksChecked = $derived(
		displayedTasks.length > 0 && checkedDisplayedTasks.length === displayedTasks.length
	);
</script>

<div
	class={[
		'collapsible grid break-inside-avoid grid-cols-1 divide-y divide-slate-700 rounded-lg shadow-md',
		{ hidden: displayedTasks.length === 0, 'opacity-75': allDisplayedTasksChecked }
	]}
>
	<button
		class="collapsible-header col-span-full flex items-center gap-2 rounded-t-lg py-1 pr-2.5 pl-3.5 text-xs backdrop-blur-md"
		onclick={() => category.toggleOpen()}
		title="click to collapse/expand"
	>
		{#if allDisplayedTasksChecked}
			<i class="fa-solid fa-check"></i>
		{:else}
			<i class={interval.icon}></i>
		{/if}

		<div class="grow text-left">
			{category.name} ({checkedDisplayedTasks.length}/{displayedTasks.length})
		</div>
		{#if allDisplayedTasksChecked}
			<i class="fa-solid fa-check"></i>
		{/if}
	</button>
	<div
		class={[
			'collapsible-content col-span-full grid grid-cols-1 divide-y divide-slate-800',
			{ closed: !category.open }
		]}
	>
		{#each category.tasks.filter((task: ResetTask) => task.display === true) as task (task.id)}
			<Task {task} {interval} {category} />
		{/each}
	</div>
</div>
