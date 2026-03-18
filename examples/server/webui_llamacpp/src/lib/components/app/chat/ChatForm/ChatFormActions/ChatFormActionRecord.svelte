<script lang="ts">
	import { Mic, Square } from '@lucide/svelte';
	import { Button } from '$lib/components/ui/button';

	interface Props {
		disabled?: boolean;
		isLoading?: boolean;
		isRecording?: boolean;
		onMicClick?: () => void;
	}

	let { disabled = false, isLoading = false, isRecording = false, onMicClick }: Props = $props();
</script>

<Button
	variant="ghost"
	size="icon"
	class="size-8 rounded-full {isRecording ? 'bg-red-500 text-white hover:bg-red-600' : ''}"
	disabled={disabled || isLoading}
	onclick={onMicClick}
	type="button"
>
	<span class="sr-only">{isRecording ? 'Stop recording' : 'Start recording'}</span>
	{#if isRecording}
		<Square class="h-4 w-4 fill-current" />
	{:else}
		<Mic class="h-4 w-4" />
	{/if}
</Button>
