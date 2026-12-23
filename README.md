# How to run VeriGraph on your PC

You type: "put the red block in the red box."
An AI makes a plan. A checker catches bad moves. The AI fixes the plan.

**No robot. No photos needed.** The AI runs free on your own PC, or you can use an online AI instead.

Just do the steps in order. For every grey box: **copy it, paste it in the terminal (Ctrl+Shift+V), press Enter, wait until it finishes.**

## You need

- Ubuntu Linux
- Python 3.10 or newer (we used 3.12)
- **One** of these:
  - an NVIDIA GPU (we used one with 16 GB), to run the AI on your PC, **or**
  - an API key, to use an online AI (Gemini, OpenAI, Claude and others)

**Using an API key?** Do Steps 1, 2 and 5, then jump to [Use an online AI instead](#use-an-online-ai-instead).

## Step 1. Install the basics

```bash
sudo apt install git curl python3-venv
```

## Step 2. Download the code

This is the original code from the people who made VeriGraph.

```bash
git clone https://github.com/daniekpo/verigraph.git
cd verigraph
git checkout -q 5c07fb8
python3 -m venv .venv
source .venv/bin/activate
pip install -e . ollama==0.6.5 hydra-core==1.3.8
```

The last line takes a while. Go get a coffee.

## Step 3. Download the AI (about 9 GB)

*Using an API key? Skip this step.*

```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama pull qwen3:14b
```

## Step 4. Give the AI more memory

*Using an API key? Skip this step.*

**DO NOT SKIP THIS.** If you skip it, the results are bad and nothing warns you.

```bash
sudo mkdir -p /etc/systemd/system/ollama.service.d
printf '[Service]\nEnvironment="OLLAMA_CONTEXT_LENGTH=16384"\n' | sudo tee /etc/systemd/system/ollama.service.d/context.conf
sudo systemctl daemon-reload
sudo systemctl restart ollama
```

Check it:

```bash
ollama run qwen3:14b "hi"
ollama ps
```

Under `CONTEXT` it must say **16384**. If it does not, do Step 4 again.

## Step 5. Add our tasks

Task scripts. Just copy and paste each one, we will refine and edit the tasks later.

**Box 1 of 3: the tasks**

```bash
mkdir -p data/tasks data/scene_graphs
echo "red block, green block, grey block, red box, green box, table" > data/global_objects.txt
cat > data/tasks/all_tasks.json <<'EOF'
[
  {"id": 0, "initial": "blocks/blocks_1", "task_type": "language", "instruction": "Put the red block in the red box and the green block in the green box.", "difficulty": "medium", "goal": "goals/lang_0"},
  {"id": 1, "initial": "blocks/blocks_1", "task_type": "language", "instruction": "Stack the blocks with grey at the bottom, red in the middle and green on top.", "difficulty": "medium", "goal": "blocks/blocks_2"},
  {"id": 2, "initial": "blocks/blocks_1", "task_type": "language", "instruction": "Put the grey block in the green box and stack the red block on top of it.", "difficulty": "medium", "goal": "goals/lang_2"},
  {"id": 3, "initial": "blocks/blocks_2", "task_type": "language", "instruction": "Unstack all the blocks onto the table.", "difficulty": "medium", "goal": "blocks/blocks_1"},
  {"id": 4, "initial": "blocks/blocks_2", "task_type": "language", "instruction": "Put the grey block in the red box and leave the other blocks on the table.", "difficulty": "hard", "goal": "goals/lang_4"},
  {"id": 5, "initial": "blocks/blocks_2", "task_type": "language", "instruction": "I want each block in the box of the same color; the grey one can stay where it is.", "difficulty": "medium", "goal": "goals/lang_0"},
  {"id": 6, "initial": "blocks/blocks_3", "task_type": "language", "instruction": "The red and green blocks are in the wrong boxes. Swap them.", "difficulty": "medium", "goal": "goals/lang_0"},
  {"id": 7, "initial": "blocks/blocks_3", "task_type": "language", "instruction": "Take the blocks out of the boxes and put them on the table.", "difficulty": "medium", "goal": "blocks/blocks_1"},
  {"id": 8, "initial": "blocks/blocks_3", "task_type": "language", "instruction": "Put the grey block on top of the green block.", "difficulty": "easy", "goal": "goals/lang_8"},
  {"id": 9, "initial": "blocks/blocks_4", "task_type": "language", "instruction": "Move the grey block into the green box and put the green block on the table.", "difficulty": "medium", "goal": "goals/lang_9"},
  {"id": 10, "initial": "blocks/blocks_4", "task_type": "language", "instruction": "Empty both boxes onto the table.", "difficulty": "hard", "goal": "blocks/blocks_1"},
  {"id": 11, "initial": "blocks/blocks_4", "task_type": "language", "instruction": "I want the grey block on top of the red block and the green block in the red box.", "difficulty": "medium", "goal": "goals/lang_11"},
  {"id": 12, "initial": "blocks/blocks_5", "task_type": "language", "instruction": "Put the green block in the red box, with the red block still on top of it.", "difficulty": "medium", "goal": "goals/lang_12"},
  {"id": 13, "initial": "blocks/blocks_5", "task_type": "language", "instruction": "Put the grey block on top of the stack.", "difficulty": "easy", "goal": "goals/lang_13"},
  {"id": 14, "initial": "blocks/blocks_5", "task_type": "language", "instruction": "Swap the positions of the red block and the grey block.", "difficulty": "medium", "goal": "goals/lang_14"},
  {"id": 15, "initial": "blocks/blocks_1", "task_type": "rearrange", "instruction": "", "difficulty": "medium", "goal": "blocks/blocks_2"},
  {"id": 16, "initial": "blocks/blocks_1", "task_type": "rearrange", "instruction": "", "difficulty": "medium", "goal": "blocks/blocks_3"},
  {"id": 17, "initial": "blocks/blocks_1", "task_type": "rearrange", "instruction": "", "difficulty": "hard", "goal": "blocks/blocks_4"},
  {"id": 18, "initial": "blocks/blocks_1", "task_type": "rearrange", "instruction": "", "difficulty": "medium", "goal": "blocks/blocks_5"},
  {"id": 19, "initial": "blocks/blocks_2", "task_type": "rearrange", "instruction": "", "difficulty": "medium", "goal": "blocks/blocks_1"},
  {"id": 20, "initial": "blocks/blocks_2", "task_type": "rearrange", "instruction": "", "difficulty": "medium", "goal": "blocks/blocks_3"},
  {"id": 21, "initial": "blocks/blocks_2", "task_type": "rearrange", "instruction": "", "difficulty": "hard", "goal": "blocks/blocks_4"},
  {"id": 22, "initial": "blocks/blocks_2", "task_type": "rearrange", "instruction": "", "difficulty": "hard", "goal": "blocks/blocks_5"},
  {"id": 23, "initial": "blocks/blocks_3", "task_type": "rearrange", "instruction": "", "difficulty": "medium", "goal": "blocks/blocks_1"},
  {"id": 24, "initial": "blocks/blocks_3", "task_type": "rearrange", "instruction": "", "difficulty": "medium", "goal": "blocks/blocks_2"},
  {"id": 25, "initial": "blocks/blocks_3", "task_type": "rearrange", "instruction": "", "difficulty": "hard", "goal": "blocks/blocks_5"},
  {"id": 26, "initial": "blocks/blocks_4", "task_type": "rearrange", "instruction": "", "difficulty": "hard", "goal": "blocks/blocks_1"},
  {"id": 27, "initial": "blocks/blocks_4", "task_type": "rearrange", "instruction": "", "difficulty": "hard", "goal": "blocks/blocks_2"},
  {"id": 28, "initial": "blocks/blocks_4", "task_type": "rearrange", "instruction": "", "difficulty": "medium", "goal": "blocks/blocks_3"},
  {"id": 29, "initial": "blocks/blocks_4", "task_type": "rearrange", "instruction": "", "difficulty": "hard", "goal": "blocks/blocks_5"},
  {"id": 30, "initial": "blocks/blocks_5", "task_type": "rearrange", "instruction": "", "difficulty": "medium", "goal": "blocks/blocks_1"},
  {"id": 31, "initial": "blocks/blocks_5", "task_type": "rearrange", "instruction": "", "difficulty": "hard", "goal": "blocks/blocks_2"},
  {"id": 32, "initial": "blocks/blocks_5", "task_type": "rearrange", "instruction": "", "difficulty": "hard", "goal": "blocks/blocks_3"},
  {"id": 33, "initial": "blocks/blocks_5", "task_type": "rearrange", "instruction": "", "difficulty": "hard", "goal": "blocks/blocks_4"},
  {"id": 34, "initial": "blocks/blocks_3", "task_type": "rearrange", "instruction": "", "difficulty": "medium", "goal": "blocks/blocks_4"}
]
EOF
```

**Box 2 of 3: where the blocks are**

```bash
cat > data/scene_graphs/cached.json <<'EOF'
{
  "blocks/blocks_1": {"nodes": ["table", "green box", "red box", "red block", "green block", "grey block"], "relations": ["green box, on, table", "red box, on, table", "red block, on, table", "green block, on, table", "grey block, on, table"]},
  "blocks/blocks_2": {"nodes": ["red block", "green block", "grey block", "red box", "green box", "table"], "relations": ["green block, on, red block", "red block, on, grey block", "green box, on, table", "red box, on, table", "grey block, on, table"]},
  "blocks/blocks_3": {"nodes": ["red block", "green block", "grey block", "red box", "green box", "table"], "relations": ["green block, in, red box", "red block, in, green box", "green box, on, table", "red box, on, table", "grey block, on, table"]},
  "blocks/blocks_4": {"nodes": ["table", "green box", "red box", "red block", "grey block", "green block"], "relations": ["green box, on, table", "red box, on, table", "red block, in, green box", "grey block, in, red box", "green block, on, grey block"]},
  "blocks/blocks_5": {"nodes": ["table", "green box", "red box", "grey block", "green block", "red block"], "relations": ["green box, on, table", "red box, on, table", "green block, on, table", "grey block, in, green box", "red block, on, green block"]}
}
EOF
cat > data/scene_graphs/gt_sg.json <<'EOF'
{
  "blocks/blocks_1": {
    "nodes": ["red block", "green block", "grey block", "red box", "green box", "table"],
    "relations": ["red block, on, table", "green block, on, table", "grey block, on, table", "red box, on, table", "green box, on, table"]
  },
  "blocks/blocks_2": {
    "nodes": ["red block", "green block", "grey block", "red box", "green box", "table"],
    "relations": ["grey block, on, table", "red block, on, grey block", "green block, on, red block", "red box, on, table", "green box, on, table"]
  },
  "blocks/blocks_3": {
    "nodes": ["red block", "green block", "grey block", "red box", "green box", "table"],
    "relations": ["red block, in, green box", "green block, in, red box", "grey block, on, table", "red box, on, table", "green box, on, table"]
  },
  "blocks/blocks_4": {
    "nodes": ["red block", "green block", "grey block", "red box", "green box", "table"],
    "relations": ["red block, in, green box", "grey block, in, red box", "green block, on, grey block", "red box, on, table", "green box, on, table"]
  },
  "blocks/blocks_5": {
    "nodes": ["red block", "green block", "grey block", "red box", "green box", "table"],
    "relations": ["green block, on, table", "red block, on, green block", "grey block, in, green box", "red box, on, table", "green box, on, table"]
  },
  "goals/lang_0": {
    "nodes": ["red block", "green block", "grey block", "red box", "green box", "table"],
    "relations": ["red block, in, red box", "green block, in, green box", "grey block, on, table", "red box, on, table", "green box, on, table"]
  },
  "goals/lang_2": {
    "nodes": ["red block", "green block", "grey block", "red box", "green box", "table"],
    "relations": ["grey block, in, green box", "red block, on, grey block", "green block, on, table", "red box, on, table", "green box, on, table"]
  },
  "goals/lang_4": {
    "nodes": ["red block", "green block", "grey block", "red box", "green box", "table"],
    "relations": ["grey block, in, red box", "red block, on, table", "green block, on, table", "red box, on, table", "green box, on, table"]
  },
  "goals/lang_8": {
    "nodes": ["red block", "green block", "grey block", "red box", "green box", "table"],
    "relations": ["green block, in, red box", "grey block, on, green block", "red block, in, green box", "red box, on, table", "green box, on, table"]
  },
  "goals/lang_9": {
    "nodes": ["red block", "green block", "grey block", "red box", "green box", "table"],
    "relations": ["red block, in, green box", "grey block, in, green box", "green block, on, table", "red box, on, table", "green box, on, table"]
  },
  "goals/lang_11": {
    "nodes": ["red block", "green block", "grey block", "red box", "green box", "table"],
    "relations": ["red block, in, green box", "grey block, on, red block", "green block, in, red box", "red box, on, table", "green box, on, table"]
  },
  "goals/lang_12": {
    "nodes": ["red block", "green block", "grey block", "red box", "green box", "table"],
    "relations": ["green block, in, red box", "red block, on, green block", "grey block, in, green box", "red box, on, table", "green box, on, table"]
  },
  "goals/lang_13": {
    "nodes": ["red block", "green block", "grey block", "red box", "green box", "table"],
    "relations": ["green block, on, table", "red block, on, green block", "grey block, on, red block", "red box, on, table", "green box, on, table"]
  },
  "goals/lang_14": {
    "nodes": ["red block", "green block", "grey block", "red box", "green box", "table"],
    "relations": ["green block, on, table", "grey block, on, green block", "red block, in, green box", "red box, on, table", "green box, on, table"]
  }
}
EOF
```

**Box 3 of 3: our small fix to the code**

```bash
cat > fix.patch <<'EOF'
diff --git a/verigraph/scripts/eval_iterative_planning.py b/verigraph/scripts/eval_iterative_planning.py
index 88dac2f..9052cea 100644
--- a/verigraph/scripts/eval_iterative_planning.py
+++ b/verigraph/scripts/eval_iterative_planning.py
@@ -203,7 +203,9 @@ def run_task_iterative(
     if full_cfg.models.api == "google":
         from verigraph.utils.gemini_chat_client import GeminiChatClient
 
-        client = GeminiChatClient(result_parser=result_parser)
+        client = GeminiChatClient(
+            model_name=full_cfg.models.llm_model, result_parser=result_parser
+        )
     elif full_cfg.models.api == "ollama":
         from verigraph.utils.ollama_chat_client import OllamaChatClient
 
@@ -239,7 +241,14 @@ def run_task_iterative(
                 max_retries=full_cfg.execution.max_retries,
             )
 
-        if not executed:
+        # Reproduction deviation: a reply with no actions and no stop token
+        # (e.g. missing <begin_action_sequence> block) counts as one error,
+        # so the paper's error_threshold (5) ends the task instead of looping forever.
+        no_actions = not steps and not end
+        if no_actions:
+            failed_steps.append((None, "NO_ACTION_SEQUENCE"))
+            error_count += 1
+        elif not executed:
             failed_steps.append((step_failed, reason.name if reason else None))
             error_count += 1
         else:
@@ -256,7 +265,9 @@ def run_task_iterative(
             "current_graph_relations": current_relations,
             "last_provided_steps": steps,
             "failed_at_step": step_failed,
-            "failure_reason": reason.name if reason else None,
+            "failure_reason": "NO_ACTION_SEQUENCE"
+            if no_actions
+            else (reason.name if reason else None),
             "executed_so_far": executed_so_far,
         }
         feedback_str = json.dumps(feedback, indent=4)
@@ -376,12 +387,21 @@ def run_tasks(cfg):
                 gt_goal_sg = json_to_graph(gt_sg_json[goal_key])
                 goal_img_path = get_scene_image_path(root_img_dir, goal_key)
 
-                pred_initial_sg = predict_scene_graph(
-                    img_path, global_objects, cfg, single_img_sg_prompt
-                )
-                pred_goal_sg = predict_scene_graph(
-                    goal_img_path, global_objects, cfg, single_img_sg_prompt
-                )
+                # Reproduction deviation: reuse cached VLM scene graphs when present.
+                if img_key in cached_initial_sg_json:
+                    LOGGER.info("Using cached initial scene graph for %s", img_key)
+                    pred_initial_sg = json_to_graph(cached_initial_sg_json[img_key])
+                else:
+                    pred_initial_sg = predict_scene_graph(
+                        img_path, global_objects, cfg, single_img_sg_prompt
+                    )
+                if goal_key in cached_initial_sg_json:
+                    LOGGER.info("Using cached goal scene graph for %s", goal_key)
+                    pred_goal_sg = json_to_graph(cached_initial_sg_json[goal_key])
+                else:
+                    pred_goal_sg = predict_scene_graph(
+                        goal_img_path, global_objects, cfg, single_img_sg_prompt
+                    )
             else:
                 if img_key in cached_initial_sg_json:
                     LOGGER.info("Using cached initial scene graph for %s", img_key)
EOF
git apply fix.patch && echo "FIX OK"
```

It must say **FIX OK**.

## Step 6. Small test (a few minutes)

```bash
python -m verigraph.scripts.eval_iterative_planning task.task_name=language task.task_ids=[1] models.api=ollama models.vlm_model=qwen3:14b models.llm_model=qwen3:14b visualization.plot_graph_images=false
```

## Step 7. See if it worked

```bash
cat "$(ls -t results/planning_iterative/*/*/results_all.json | head -1)"
```

Look at `accuracy` at the top. **1.0 = it worked.** 0.0 = it failed that task.

Ignore `accuracy_on_pred` and `goal_graph_accurate`. They are broken.

## Step 8. Run everything

15 "tell it what to do" tasks, about 20 minutes:

```bash
python -m verigraph.scripts.eval_iterative_planning task.task_name=language models.api=ollama models.vlm_model=qwen3:14b models.llm_model=qwen3:14b visualization.plot_graph_images=false
```

20 "make setup A look like setup B" tasks, about 40 minutes:

```bash
python -m verigraph.scripts.eval_iterative_planning task.task_name=rearrange models.api=ollama models.vlm_model=qwen3:14b models.llm_model=qwen3:14b visualization.plot_graph_images=false
```

Then do Step 7 again to see the score.

**What we got: 13 out of 15 (0.87) and 18 out of 20 (0.90).** A task or two more or less is normal.

## Try your own task

1. Open `data/tasks/all_tasks.json`.
2. Find the line with `"id": 1`. Change its `instruction` to what you want.
3. Change `initial` (the start) and `goal` (the correct ending). Pick from this list:

| Name | What it looks like |
|---|---|
| `blocks/blocks_1` | all blocks on the table |
| `blocks/blocks_2` | stack: grey bottom, red middle, green top |
| `blocks/blocks_3` | red in green box, green in red box, grey on table |
| `blocks/blocks_4` | red in green box, grey in red box, green on grey |
| `blocks/blocks_5` | green on table, red on green, grey in green box |

4. Do Step 6 and Step 7 again.

## Use an online AI instead

No good GPU? Rent a brain. Do Steps 1, 2 and 5 first. Then pick **A** or **B**.

**Read this first:**

- Online AI can **cost money**. One task needs about 3 or more AI calls. Start with one task.
- Your key is like a password. **Never** send it to anyone or put it on GitHub.
- Our scores are from the local AI. Another AI will give different scores.

### A. Gemini (Google)

1. Get a key: https://aistudio.google.com/apikey
2. Save it. Paste this, press Enter, then paste your key and press Enter. **You will not see the key. That is normal.**

```bash
read -rsp "Paste your key: " K && printf 'GOOGLE_API_KEY=%s\n' "$K" > .env && echo " SAVED"
```

3. Run the small test:

```bash
python -m verigraph.scripts.eval_iterative_planning task.task_name=language task.task_ids=[1] models.api=google models.vlm_model=gemini-3.8-flash models.llm_model=gemini-3.8-flash visualization.plot_graph_images=false
```

The free plan gave us only **20 calls per day**. That is just a few tasks. If you run out in the middle, that run's score is lost, so run a few at a time, like `task.task_ids=[1,2]`.

### B. OpenAI, Claude, OpenRouter, Groq

1. Fix one old setting (do this once). Without it, newer AIs give an error or get cut off.

```bash
sed -i -E '/^ +(temperature|max_tokens|top_p|frequency_penalty|presence_penalty|seed)=.*,$/d' verigraph/utils/chat_client.py && echo "FIX OK"
```

2. Get a key from your company's website, then save it the same way as above. **You will not see the key.**

```bash
read -rsp "Paste your key: " K && printf 'OPENAI_API_KEY=%s\n' "$K" > .env && echo " SAVED"
```

Yes, it is called `OPENAI_API_KEY` even for the others. Leave it.

3. Tell it which company. **OpenAI: skip this.** The others: paste **only your line**.

Claude:

```bash
echo 'OPENAI_BASE_URL=https://api.anthropic.com/v1/' >> .env
```

OpenRouter:

```bash
echo 'OPENAI_BASE_URL=https://openrouter.ai/api/v1' >> .env
```

Groq:

```bash
echo 'OPENAI_BASE_URL=https://api.groq.com/openai/v1' >> .env
```

4. Pick a model name. Copy it exactly from the list:

| Company | Where to find the name |
|---|---|
| OpenAI | https://platform.openai.com/docs/models |
| Claude | https://platform.claude.com/docs/en/models/overview (for example `claude-sonnet-5-6`) |
| OpenRouter | https://openrouter.ai/models |
| Groq | https://console.groq.com/docs/models |

5. Run the small test. Change `PUT_MODEL_NAME_HERE` first:

```bash
MODEL=PUT_MODEL_NAME_HERE
python -m verigraph.scripts.eval_iterative_planning task.task_name=language task.task_ids=[1] models.api=gpt models.vlm_model=$MODEL models.llm_model=$MODEL visualization.plot_graph_images=false
```

Yes, it says `gpt` for all of them. Leave it.

*We tested way B with a stand-in on our own PC, not with a paid key from each company. If one fails, tell us.*

### After the small test (A and B)

- See the score: do Step 7.
- Run all 15 tasks: same command, but delete `task.task_ids=[1]`.
- Run the other 20 tasks: also change `language` to `rearrange`.
- Change company: save the new key again. It replaces the old one. For B, do number 3 again too.

### Online AI errors

- **401, or "API key not valid":** the key is wrong. Save it again.
- **404 or "model not found":** the model name is wrong. Copy it again.
- **429 or "quota":** you ran out of free calls or money. Wait, or add credit.

## Came back later? New terminal?

Go back into the `verigraph` folder, then run this first:

```bash
source .venv/bin/activate
```

## Broken?

- **Bad results:** run `ollama ps`. It must say 16384. If not, do Step 4 again.
- **"No module named verigraph":** see "New terminal?" above.
- **Asks for an OpenAI key (and you use the local AI), Graphviz, or a missing photo:** you did not copy the whole command.
- **Very slow:** close other programs that use the GPU.
- **Stuck on one task forever:** press Ctrl+C and run it again.

## Credit

VeriGraph is **not ours**. It is by Ekpo et al.: [paper](https://arxiv.org/abs/2411.10446), [code](https://github.com/daniekpo/verigraph) (MIT License). This is an unofficial guide. We used a free local AI and our own tasks, so our scores are not directly comparable to the paper's.
