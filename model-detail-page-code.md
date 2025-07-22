<!-- 
  Model Detail Modal HTML
  This code should be placed just before the closing </body> tag in your main HTML file.
  It's hidden by default and becomes visible when a model card is clicked.
-->
<div id="modelDetailModal" class="fixed inset-0 bg-black bg-opacity-60 hidden items-center justify-center p-4 z-50 transition-opacity duration-300">
  <div id="modalContent" class="bg-gray-800 text-gray-200 rounded-2xl shadow-2xl w-full max-w-3xl max-h-[90vh] overflow-y-auto transform scale-95 transition-transform duration-300">
    <!-- Modal Header -->
    <div class="flex justify-between items-center p-5 border-b border-gray-700 sticky top-0 bg-gray-800 z-10">
      <div class="flex items-center space-x-4">
        <img id="modalModelLogo" src="" alt="Model Logo" class="w-10 h-10 rounded-lg">
        <h2 id="modalModelName" class="text-2xl font-bold text-white">Model Name</h2>
      </div>
      <button id="closeModal" class="text-gray-400 hover:text-white transition-colors">
        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path></svg>
      </button>
    </div>

    <!-- Modal Body -->
    <div class="p-6">
      <p id="modalModelDescription" class="mb-6 text-gray-400">Model description goes here.</p>
      
      <!-- Benchmarks Section -->
      <div class="mb-6">
        <h3 class="text-xl font-semibold mb-3 text-white">Performance Benchmarks</h3>
        <div id="modalBenchmarks" class="grid grid-cols-1 md:grid-cols-2 gap-4 text-center">
          <!-- Benchmark items will be injected by JavaScript -->
        </div>
      </div>

      <!-- Cost Breakdown Section -->
      <div class="mb-6">
        <h3 class="text-xl font-semibold mb-3 text-white">Cost Breakdown</h3>
        <div class="bg-gray-700/50 rounded-lg p-4">
          <table class="w-full">
            <thead>
              <tr class="border-b border-gray-600">
                <th class="text-left p-2 font-normal text-gray-400">Context</th>
                <th class="text-right p-2 font-normal text-gray-400">Price (per 1M tokens)</th>
              </tr>
            </thead>
            <tbody id="modalCost">
              <!-- Cost items will be injected by JavaScript -->
            </tbody>
          </table>
        </div>
      </div>

      <!-- API & Docs Section -->
      <div>
        <h3 class="text-xl font-semibold mb-3 text-white">Resources</h3>
        <div class="flex flex-col sm:flex-row gap-4">
          <a id="modalApiEndpoint" href="#" target="_blank" class="flex-1 bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 px-4 rounded-lg text-center transition-all duration-300">
            View API Endpoint
          </a>
          <a id="modalDocsLink" href="#" target="_blank" class="flex-1 bg-gray-600 hover:bg-gray-700 text-white font-bold py-3 px-4 rounded-lg text-center transition-all duration-300">
            Official Documentation
          </a>
        </div>
      </div>
    </div>
  </div>
</div>
