/*
  Model Detail JS
  This script handles opening, closing, and populating the model detail modal.
*/
document.addEventListener('DOMContentLoaded', () => {
  // --- 1. DATA SETUP ---
  // This is an *example* of how to update your aiModelsData.
  // Ideally, this data comes from the backend API you'll build in Step 2.
  const aiModelsData = {
    "gemini-1.5-pro": {
      "name": "Gemini 1.5 Pro",
      "developer": "Google",
      "logo": "https://i.imgur.com/rNA2g31.png", // Example logo URL
      "description": "Google's next-generation multimodal model, capable of understanding long contexts and various data formats.",
      "benchmarks": {
        "MMLU": "90.0%",
        "HumanEval": "74.4%"
      },
      "cost": {
        "Input": "$3.50",
        "Output": "$10.50"
      },
      "apiEndpoint": "https://ai.google.dev/api/rest/v1beta/models/gemini-1.5-pro:generateContent",
      "docsLink": "https://ai.google.dev/docs/gemini_api_overview"
    },
    "gpt-4-turbo": {
      "name": "GPT-4 Turbo",
      "developer": "OpenAI",
      "logo": "https://i.imgur.com/tJImY1j.png", // Example logo URL
      "description": "The latest GPT-4 model with a 128k context window and knowledge up to April 2023.",
       "benchmarks": {
        "MMLU": "86.4%",
        "HumanEval": "67.0%"
      },
      "cost": {
        "Input": "$10.00",
        "Output": "$30.00"
      },
      "apiEndpoint": "https://api.openai.com/v1/chat/completions",
      "docsLink": "https://platform.openai.com/docs/models/gpt-4-and-gpt-4-turbo"
    }
    // ... add other models here with the new fields
  };

  // --- 2. MODAL ELEMENTS ---
  const modal = document.getElementById('modelDetailModal');
  const modalContent = document.getElementById('modalContent');
  const closeModalBtn = document.getElementById('closeModal');
  const modelCards = document.querySelectorAll('.model-card'); // Use a class for your model cards

  // --- 3. HELPER FUNCTIONS ---
  const openModal = (modelId) => {
    const modelData = aiModelsData[modelId];
    if (!modelData) {
      console.error("Model data not found for ID:", modelId);
      return;
    }

    // Populate modal with data
    document.getElementById('modalModelLogo').src = modelData.logo;
    document.getElementById('modalModelName').textContent = modelData.name;
    document.getElementById('modalModelDescription').textContent = modelData.description;
    
    // Populate benchmarks
    const benchmarksContainer = document.getElementById('modalBenchmarks');
    benchmarksContainer.innerHTML = ''; // Clear previous data
    for (const [key, value] of Object.entries(modelData.benchmarks)) {
        benchmarksContainer.innerHTML += `
            <div class="bg-gray-700/50 rounded-lg p-3">
                <div class="text-sm text-gray-400">${key}</div>
                <div class="text-2xl font-bold text-white">${value}</div>
            </div>
        `;
    }

    // Populate cost
    const costContainer = document.getElementById('modalCost');
    costContainer.innerHTML = ''; // Clear previous data
    for (const [key, value] of Object.entries(modelData.cost)) {
        costContainer.innerHTML += `
            <tr>
                <td class="p-2">${key}</td>
                <td class="text-right p-2 font-semibold text-green-400">${value}</td>
            </tr>
        `;
    }

    // Populate links
    document.getElementById('modalApiEndpoint').href = modelData.apiEndpoint;
    document.getElementById('modalDocsLink').href = modelData.docsLink;

    // Show the modal with animations
    modal.classList.remove('hidden');
    modal.classList.add('flex');
    setTimeout(() => {
        modal.classList.remove('opacity-0');
        modalContent.classList.remove('scale-95');
    }, 10); // Small delay to ensure transition triggers
  };

  const closeModal = () => {
    modalContent.classList.add('scale-95');
    modal.classList.add('opacity-0');
    setTimeout(() => {
        modal.classList.add('hidden');
        modal.classList.remove('flex');
    }, 300); // Match duration of transition
  };

  // --- 4. EVENT LISTENERS ---
  
  // Add click listener to each model card
  modelCards.forEach(card => {
    card.addEventListener('click', () => {
      // Ensure your model cards have a `data-model-id` attribute
      // e.g., <div class="model-card" data-model-id="gemini-1.5-pro">...</div>
      const modelId = card.dataset.modelId;
      openModal(modelId);
    });
  });

  // Close modal when the close button is clicked
  closeModalBtn.addEventListener('click', closeModal);

  // Close modal when clicking on the background overlay
  modal.addEventListener('click', (event) => {
    if (event.target === modal) {
      closeModal();
    }
  });
  
  // Close modal with the 'Escape' key
  document.addEventListener('keydown', (event) => {
    if (event.key === 'Escape') {
      closeModal();
    }
  });
});
