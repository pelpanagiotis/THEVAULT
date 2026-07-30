# Unity CLI + Generative 3D Assets Workflow

> The ultimate workflow: no manual asset creation, infinite content variety, fully automated

## The Vision

**Generative 3D + Unity CLI = Dynamic game asset creation at runtime**

Create unique game assets (characters, enemies, NPCs) on demand without artists. Use an AI API to generate 3D meshes, download them into your project, and instantiate them with full animation setup—all from the terminal.

## Architecture Flow

```
1. Generative AI API
   ↓
2. Download .fbx/.obj → Assets/
   ↓
3. Unity imports .fbx (auto-imports on file detection)
   ↓
4. unity eval loads & instantiates mesh
   ↓
5. Character in scene, ready for play
```

### Step Breakdown

|Step|What|How|
|---|---|---|
|**1**|Generative AI API|Meshy, Replicate, Leonardo, Tripo3D, or custom model generates mesh|
|**2**|Download mesh|Bash script fetches .fbx/.obj from API, saves to `Assets/` folder|
|**3**|Unity imports|Editor auto-detects new file and imports as mesh asset|
|**4**|CLI instantiates|`unity eval` loads mesh, builds character, adds animator + physics|
|**5**|Ready|Character in scene, exportable or testable immediately|

## Example: Generate 5 Unique Enemies

```bash
#!/bin/bash

# 1. Generate 5 unique enemy meshes via API
for i in {1..5}; do
  curl -X POST https://api.meshy.ai/v1/text-to-3d \
    -H "Authorization: Bearer YOUR_KEY" \
    -d "{
      \"prompt\": \"sci-fi robot enemy variant $i\",
      \"art_style\": \"game asset\"
    }" > mesh_$i.json
  
  # Extract download URL and fetch
  MESH_URL=$(jq -r '.mesh_url' mesh_$i.json)
  wget $MESH_URL -O Assets/Enemies/Enemy_$i.fbx
done

# 2. Wait for Unity to import
sleep 5

# 3. Load each mesh and create character
unity eval "
var enemies = new System.Collections.Generic.List<string>();
for(int i = 1; i <= 5; i++) {
  var prefab = UnityEditor.AssetDatabase.LoadAssetAtPath(
    'Assets/Enemies/Enemy_' + i + '.fbx',
    typeof(UnityEngine.GameObject)
  ) as UnityEngine.GameObject;
  
  if(prefab != null) {
    var enemy = UnityEngine.Object.Instantiate(prefab);
    enemy.name = 'Enemy_' + i;
    enemy.transform.position = new UnityEngine.Vector3(i * 2, 0, 5);
    
    // Add animator
    var animator = enemy.AddComponent<UnityEngine.Animator>();
    animator.runtimeAnimatorController = UnityEditor.AssetDatabase.LoadAssetAtPath(
      'Assets/Controllers/EnemyController.controller',
      typeof(UnityEngine.RuntimeAnimatorController)
    ) as UnityEngine.RuntimeAnimatorController;
    
    enemies.Add(enemy.name);
  }
}
return 'Created ' + enemies.Count + ' enemies';
"

# 4. Save and done
echo "Scene ready with 5 unique procedural enemies"
```

## Real-World Use Cases

### Procedural Game Content

Generate unique enemies, NPCs, or bosses every level without hiring artists. Each playthrough has completely different assets.

### Rapid Prototyping

Test game ideas with generated assets in minutes instead of weeks. No art pipeline bottleneck.

### Player-Driven Creation

Players describe a character → API generates → loaded into game instantly. True dynamic content.

### AI-Driven Testing

Generate test scenarios with unique assets for automated QA. Every test run has different environments and enemies.

## Technology Stack Options

|API|Strengths|
|---|---|
|**Meshy**|Text-to-3D, fast generation, exports .fbx directly|
|**Replicate**|Runs various 3D models (Point-E, Shap-E), flexible|
|**Leonardo.AI**|Game asset generation with style consistency|
|**Tripo3D**|Image-to-3D and text-to-3D, optimized for games|
|**Custom model**|Host your own mesh generation (Hugging Face, local)|

## Key Advantages

- **No manual asset creation** — Generative AI creates unique models on demand
- **Fully automated** — API → .fbx → Unity → scene in seconds
- **Infinite variety** — Each call generates different characters, not copies
- **Scalable** — Spawn 1,000 unique enemies without hiring artists
- **Player-driven** — Let players describe characters that get generated in real-time
- **No code changes** — Just bash scripts and `unity eval` — no engine rebuilds

## How This Changes Everything

### Before (Traditional Workflow)

1. Artist creates character model in Blender (days)
2. Rig bones and set up skeleton (1-2 days)
3. Export as .fbx, import to Unity
4. Add animator and configure (hours)
5. Add physics components (hours)
6. Test and iterate (more days)
7. Deploy
8. Result: 1 unique character, weeks of work

### After (Generative + CLI Workflow)

1. `curl` to API with prompt (seconds)
2. Bash script downloads .fbx (seconds)
3. `unity eval` loads mesh, adds all components (seconds)
4. Scene ready (total: <1 minute)
5. Result: Infinite unique characters, automated

### Cost Impact

- Traditional: Hire 3D artists ($50k-150k/year per person)
- Generative: API calls ($0.01-0.50 per model)

## Example Prompt Ideas

```bash
# Character generation prompts
"Fantasy elf wizard with staff, wearing robes"
"Sci-fi robot soldier, metallic texture, military design"
"Medieval knight in full armor, holding sword and shield"
"Dark souls inspired boss creature, demonic design"
"Futuristic cyborg, neon accents, aggressive stance"

# Procedural variety in prompts
"Robot enemy variant #1" (generates unique each time)
"Enemy type: ranged, style: cyberpunk, size: medium"
"Boss character, threat level: high, color theme: red"
```

## Integration Checklist

- [ ] Choose a 3D generation API (Meshy, Replicate, etc.)
- [ ] Get API key and test with a simple curl request
- [ ] Write bash script to automate download pipeline
- [ ] Test Unity asset import on generated .fbx files
- [ ] Write `unity eval` script to load and instantiate meshes
- [ ] Add animator controller references (must be pre-configured)
- [ ] Set up rigidbody and collider defaults in eval
- [ ] Test full pipeline: API → file → import → instantiate
- [ ] Automate with CI/CD for every game build

## Tags

#unity #cli #generative-ai #3d-modeling #procedural-content #game-development #automation