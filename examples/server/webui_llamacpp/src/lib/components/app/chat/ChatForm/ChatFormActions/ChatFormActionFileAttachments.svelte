<script lang="ts">
	import { Paperclip } from '@lucide/svelte';
	import { Button } from '$lib/components/ui/button';

	interface Props {
		disabled?: boolean;
		onClick?: () => void;
	}

	let { disabled = false, onClick }: Props = $props();
</script>

<Button
	variant="ghost"
	size="icon"
	class="size-8 rounded-full"
	{disabled}
	onclick={onClick}
	type="button"
>
	<span class="sr-only">Add attachment</span>
	<Paperclip class="h-4 w-4" />
</Button>
