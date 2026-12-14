# Real-engine QA (waves that touch prompts, output validators or token caps)

The test fake proves the plumbing, never the fitness of a rule or a prompt: a wave that changes model prompts, validators or caps is green by construction, because the fake was written to satisfy the validators. Before declaring such a wave done, run the real model once end-to-end through the app (budget the cost). That is where the failures live, and they are product-breaking:

- a prompt that grew past the output cap — every generation truncates; re-check the cap whenever the prompt asks for more text;
- a validator that rejects most real drafts — the pool starves and the feature reads as "AI failed". A rule on model output must encode the actual harm, not a proxy, and every output filter logs its keep/drop ratio **per rule** so the next starvation is one grep away;
- structural metadata a model fills on 28 of 30 nodes — null the missing field, reject only wrong values; rejecting the whole result for one gap throws away the paid call;
- a word-list filter that collides with the domain — match phrasings, not words;
- a cached-result path keyed on the old inputs — a stored result returned for a different variant. Only a human clicking the new option finds it.

Make the real-engine pass a ticket of its own with a resumable runner (existing rows → fill only what is missing) that emits a report (counts, costs, links), so the stakeholder review is a file and a retry costs the remainder, not the whole budget.
