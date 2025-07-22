<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Models Dashboard</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        /* Custom styles for Inter font and general body */
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f0f2f5; /* Light gray background */
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 2rem;
        }
        /* Ensure modal covers entire screen */
        #modelModal {
            z-index: 1000; /* High z-index to ensure it's on top */
        }
    </style>
</head>
<body>

    <div class="container mx-auto p-4">
        <h1 class="text-4xl font-bold text-center text-gray-800 mb-8">Available AI Models</h1>

        <!-- Models Grid Container -->
        <div id="modelsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <!-- Model cards will be rendered here by JavaScript -->
        </div>
    </div>

    <!-- Model Detail Modal -->
    <div id="modelModal" class="fixed inset-0 bg-black bg-opacity-50 hidden items-center justify-center">
        <div class="bg-white rounded-xl shadow-xl max-w-lg w-full p-6 relative m-4">
            <button id="modalClose" class="absolute top-4 right-4 text-gray-500 hover:text-gray-800 text-2xl font-bold">✕</button>
            <h2 id="modalTitle" class="text-3xl font-bold mb-2 text-gray-900"></h2>
            <p id="modalProvider" class="text-base text-gray-600 mb-4"></p>

            <div class="mb-4 p-4 bg-gray-50 rounded-lg">
                <h3 class="font-semibold text-lg mb-2 text-gray-800">Benchmarks:</h3>
                <div id="modalBenchmarks" class="text-sm text-gray-700 space-y-1"></div>
            </div>

            <div class="mb-4 p-4 bg-gray-50 rounded-lg">
                <h3 class="font-semibold text-lg mb-2 text-gray-800">Links:</h3>
                <div id="modalLinks" class="text-sm text-gray-700 space-y-1"></div>
            </div>

            <div class="text-sm text-gray-500 mt-6 pt-4 border-t border-gray-200">
                <strong>API Endpoint:</strong> <span id="modalEndpoint"></span>
            </div>
        </div>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            // AI Models Data
            const aiModelsData = [
                {
                    id: "gpt-3.5-turbo",
                    name: "GPT-3.5 Turbo",
                    provider: "OpenAI",
                    use_cases: ["general text generation", "chatbots", "summarization"],
                    context_length: 16385,
                    cost: { input: 0.50, output: 1.50 },
                    notes: "Cost-effective model, good for many everyday tasks.",
                    benchmarks: {
                        MMLU: "70.0%",
                        HumanEval: "48.1%"
                    },
                    links: {
                        docs: "https://platform.openai.com/docs/models/gpt-3-5",
                        paper: "https://openai.com/blog/chatgpt",
                        api: "https://platform.openai.com/docs/api-reference/chat"
                    },
                    api_endpoint: "/v1/chat/completions"
                },
                {
                    id: "claude-3-opus",
                    name: "Claude 3 Opus",
                    provider: "Anthropic",
                    use_cases: ["complex reasoning", "advanced analysis", "long context tasks"],
                    context_length: 200000,
                    cost: { input: 15.00, output: 75.00 },
                    notes: "Anthropic's most intelligent model, excelling in complex tasks.",
                    benchmarks: {
                        MMLU: "86.8%",
                        HumanEval: "84.9%"
                    },
                    links: {
                        docs: "https://docs.anthropic.com/claude/docs/models-overview",
                        paper: "https://www.anthropic.com/news/claude-3-family",
                        api: "https://docs.anthropic.com/claude/reference/messages_post"
                    },
                    api_endpoint: "/v1/messages"
                },
                // --- NEW GPT-4o MODEL ---
                {
                    id: "gpt-4o",
                    name: "GPT-4o",
                    provider: "OpenAI",
                    use_cases: [
                        "multimodal tasks (text, audio, image, video)",
                        "language generation",
                        "code generation",
                        "creative content",
                        "summarization",
                        "translation"
                    ],
                    context_length: 128000,
                    cost: { input: 5.00, output: 15.00 }, // Costs are typically per million tokens
                    notes: "Omni-model that processes text, audio, image, and video. Designed for improved safety and efficiency.",
                    benchmarks: {
                        MMLU: "87.2%",
                        HumanEval: "92.5%"
                    },
                    links: {
                        docs: "https://platform.openai.com/docs/models/gpt-4o",
                        paper: "https://openai.com/index/hello-gpt-4o/", // Official announcement link
                        api: "https://platform.openai.com/docs/api-reference/chat"
                    },
                    api_endpoint: "/v1/chat/completions"
                }
            ];

            // Modal elements
            const modal = document.getElementById('modelModal');
            const closeBtn = document.getElementById('modalClose');
            const titleEl = document.getElementById('modalTitle');
            const providerEl = document.getElementById('modalProvider');
            const benchEl = document.getElementById('modalBenchmarks');
            const linksEl = document.getElementById('modalLinks');
            const endpointEl = document.getElementById('modalEndpoint');
            const modelsGrid = document.getElementById('modelsGrid');

            // Open modal with data for a given model ID
            function openModelDetail(id) {
                const model = aiModelsData.find(m => m.id === id);
                if (!model) {
                    console.error(`Model with ID "${id}" not found.`);
                    return;
                }

                titleEl.textContent = model.name;
                providerEl.textContent = `Provider: ${model.provider}`;

                // Benchmarks
                if (model.benchmarks && Object.keys(model.benchmarks).length > 0) {
                    benchEl.innerHTML = Object.entries(model.benchmarks)
                        .map(([k, v]) => `<p><strong>${k}:</strong> ${v}</p>`)
                        .join('');
                } else {
                    benchEl.innerHTML = '<p class="text-gray-500">No benchmark data available.</p>';
                }

                // Links
                if (model.links && Object.keys(model.links).length > 0) {
                    linksEl.innerHTML = `
                        ${model.links.docs ? `<p><strong>Docs:</strong> <a href="${model.links.docs}" target="_blank" class="text-blue-600 hover:underline">${model.links.docs}</a></p>` : ''}
                        ${model.links.paper ? `<p><strong>Paper/Announcement:</strong> <a href="${model.links.paper}" target="_blank" class="text-blue-600 hover:underline">${model.links.paper}</a></p>` : ''}
                        ${model.links.api ? `<p><strong>API Reference:</strong> <a href="${model.links.api}" target="_blank" class="text-blue-600 hover:underline">${model.links.api}</a></p>` : ''}
                    `;
                } else {
                    linksEl.innerHTML = '<p class="text-gray-500">No links available.</p>';
                }

                endpointEl.textContent = model.api_endpoint || 'N/A';

                modal.classList.remove('hidden');
                modal.classList.add('flex');
            }

            // Close modal
            closeBtn.addEventListener('click', () => {
                modal.classList.add('hidden');
                modal.classList.remove('flex');
            });

            // Close modal when clicking outside of it
            modal.addEventListener('click', (e) => {
                if (e.target === modal) {
                    modal.classList.add('hidden');
                    modal.classList.remove('flex');
                }
            });

            // Function to render models and attach click listeners
            function renderModels(models) {
                if (!modelsGrid) {
                    console.error("Error: 'modelsGrid' element not found.");
                    return;
                }
                modelsGrid.innerHTML = ''; // Clear existing models
                models.forEach(model => {
                    const card = document.createElement('div');
                    card.className = 'bg-white rounded-xl shadow-lg p-6 cursor-pointer hover:shadow-xl transition-all duration-300 transform hover:-translate-y-1 border border-gray-200';
                    card.innerHTML = `
                        <h3 class="text-2xl font-semibold mb-2 text-gray-900">${model.name}</h3>
                        <p class="text-gray-700 mb-1"><strong>Provider:</strong> ${model.provider}</p>
                        <p class="text-gray-700 mb-1"><strong>Context Length:</strong> ${model.context_length} tokens</p>
                        <p class="text-gray-700 mb-1"><strong>Input Cost:</strong> $${model.cost.input.toFixed(2)}/M tokens</p>
                        <p class="text-gray-700 mb-4"><strong>Output Cost:</strong> $${model.cost.output.toFixed(2)}/M tokens</p>
                        <div class="text-sm text-gray-600">
                            <p>${model.notes || 'No notes available.'}</p>
                        </div>
                    `;
                    card.addEventListener('click', () => openModelDetail(model.id));
                    modelsGrid.appendChild(card);
                });
            }

            // Initial render of all models
            renderModels(aiModelsData);
        });
    </script>
</body>
</html>
