<script lang="ts">
	import { ArrowUp, Square } from '@lucide/svelte';
	import { Button } from '$lib/components/ui/button';
	import {
		ChatFormActionFileAttachments,
		ChatFormActionRecord
	} from '$lib/components/app';

	interface Props {
		canSend?: boolean;
		disabled?: boolean;
		isLoading?: boolean;
		isRecording?: boolean;
		onFileUpload?: () => void;
		onMicClick?: () => void;
		onStop?: () => void;
	}

	let {
		canSend = false,
		disabled = false,
		isLoading = false,
		isRecording = false,
		onFileUpload,
		onMicClick,
		onStop
	}: Props = $props();
</script>

<div class="mt-3 flex items-center justify-between gap-2">
	<div class="flex items-center gap-2">
		<ChatFormActionFileAttachments {disabled} onClick={onFileUpload} />
		<ChatFormActionRecord {disabled} {isLoading} {isRecording} {onMicClick} />
	</div>

	{#if isLoading}
		<Button
			variant="secondary"
			size="icon"
			class="size-8 rounded-full"
			onclick={onStop}
			type="button"
		>
			<span class="sr-only">Stop generation</span>
			<Square class="h-4 w-4 fill-current" />
		</Button>
	{:else}
		<Button
			variant="default"
			size="icon"
			class="size-8 rounded-full"
			disabled={disabled || !canSend}
			type="submit"
		>
			<span class="sr-only">Send message</span>
			<ArrowUp class="h-4 w-4" />
		</Button>
	{/if}
</div>
