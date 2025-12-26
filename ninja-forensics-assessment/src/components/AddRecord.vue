<template>
  <div class="flex h-screen bg-gray-100">
    <!-- Sidebar -->
    <div :class="[
      'bg-white shadow-lg transition-all duration-300 fixed left-0 top-0 h-full z-50',
      sidebarExpanded ? 'w-64' : 'w-16'
    ]">
      <!-- Logo Section -->
      <div class="p-4 border-b border-gray-200">
        <div class="flex items-center justify-center">
          <div v-if="sidebarExpanded" class="flex items-center space-x-2">
            <div class="w-8 h-8 bg-gradient-to-br from-teal-400 to-blue-600 rounded-lg flex items-center justify-center">
              <span class="text-white font-bold text-sm">NF</span>
            </div>
          </div>
          <button @click="toggleSidebar" class="absolute right-2 p-2 rounded-md hover:bg-gray-100">
            <svg class="w-5 h-5 text-gray-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
            </svg>
          </button>
        </div>
      </div>
      
      <!-- Navigation Menu -->
      <nav class="mt-4 px-3">
        <div class="space-y-2">
          <!-- Dashboard -->
          <div @click="navigateToDashboard" class="flex items-center space-x-3 p-3 rounded-lg hover:bg-gray-50 text-gray-700 cursor-pointer">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2H6a2 2 0 01-2-2V6zM14 6a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2h-2a2 2 0 01-2-2V6zM4 16a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2H6a2 2 0 01-2-2v-2zM14 16a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2h-2a2 2 0 01-2-2v-2z"></path>
            </svg>
            <span v-if="sidebarExpanded">Dashboard</span>
          </div>
          
          <!-- Records (Active) -->
          <div class="flex items-center space-x-3 p-3 rounded-lg bg-blue-50 text-blue-700">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 7v10a2 2 0 002 2h14a2 2 0 002-2V9a2 2 0 00-2-2H5a2 2 0 00-2-2z"></path>
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 5a2 2 0 012-2h4a2 2 0 012 2v6H8V5z"></path>
            </svg>
            <span v-if="sidebarExpanded" class="font-medium">Records</span>
          </div>
          
          <!-- My Account -->
          <div class="flex items-center space-x-3 p-3 rounded-lg hover:bg-gray-50 text-gray-700">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"></path>
            </svg>
            <span v-if="sidebarExpanded">My Account</span>
          </div>
          
          <!-- Users -->
          <div class="flex items-center space-x-3 p-3 rounded-lg hover:bg-gray-50 text-gray-700">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197m13.5-9a2.5 2.5 0 11-5 0 2.5 2.5 0 015 0z"></path>
            </svg>
            <span v-if="sidebarExpanded">Users</span>
          </div>
          
          <!-- Security -->
          <div class="flex items-center space-x-3 p-3 rounded-lg hover:bg-gray-50 text-gray-700">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"></path>
            </svg>
            <span v-if="sidebarExpanded">Security</span>
          </div>
          
          <!-- Change Theme -->
          <div class="flex items-center space-x-3 p-3 rounded-lg hover:bg-gray-50 text-gray-700">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9.663 17h4.673M12 3v1m6.364 1.636l-.707.707M21 12h-1M4 12H3m3.343-5.657l-.707-.707m2.828 9.9a5 5 0 117.072 0l-.548.547A3.374 3.374 0 0014 18.469V19a2 2 0 11-4 0v-.531c0-.895-.356-1.754-.988-2.386l-.548-.547z"></path>
            </svg>
            <span v-if="sidebarExpanded">Change Theme</span>
          </div>
          
          <!-- Info -->
          <div class="flex items-center space-x-3 p-3 rounded-lg hover:bg-gray-50 text-gray-700">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
            </svg>
            <span v-if="sidebarExpanded">Info</span>
          </div>
        </div>
      </nav>
    </div>

    <!-- Main Content -->
    <div :class="[
      'flex-1 transition-all duration-300',
      sidebarExpanded ? 'ml-64' : 'ml-16'
    ]">
      <!-- Header -->
      <header class="bg-white shadow-sm border-b border-gray-200 p-4 sm:p-6">
        <div class="flex items-center justify-between">
          <div class="flex items-center space-x-3">
            <div class="w-6 h-6 sm:w-8 sm:h-8 bg-green-500 rounded-lg flex items-center justify-center">
              <svg class="w-4 h-4 sm:w-5 sm:h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6v6m0 0v6m0-6h6m-6 0H6"></path>
              </svg>
            </div>
            <h1 class="text-xl sm:text-2xl font-bold text-blue-800">Add Record</h1>
          </div>
          <div class="flex items-center space-x-3">
            <button class="p-2 rounded-md hover:bg-gray-100 transition-colors duration-200">
              <svg class="w-5 h-5 text-gray-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
              </svg>
            </button>
            <button class="w-6 h-6 sm:w-8 sm:h-8 bg-red-500 rounded-full flex items-center justify-center hover:bg-red-600 transition-colors duration-200">
              <svg class="w-3 h-3 sm:w-4 sm:h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
              </svg>
            </button>
          </div>
        </div>
      </header>

      <!-- Progress Indicator -->
      <div class="bg-white p-4 sm:p-6 border-b border-gray-200">
        <div class="flex items-center justify-center space-x-2 sm:space-x-4">
          <div class="flex items-center">
            <div :class="['w-8 h-8 sm:w-10 sm:h-10 rounded-full flex items-center justify-center text-sm font-medium', 
              currentStep >= 1 ? 'bg-blue-600 text-white' : 'bg-gray-200 text-gray-500']">
              1
            </div>
            <div class="w-8 sm:w-16 h-0.5 bg-gray-200 ml-2 sm:ml-4"></div>
          </div>
          <div class="flex items-center">
            <div :class="['w-8 h-8 sm:w-10 sm:h-10 rounded-full flex items-center justify-center text-sm font-medium', 
              currentStep >= 2 ? 'bg-blue-600 text-white' : 'bg-gray-200 text-gray-500']">
              2
            </div>
            <div class="w-8 sm:w-16 h-0.5 bg-gray-200 ml-2 sm:ml-4"></div>
          </div>
          <div class="flex items-center">
            <div :class="['w-8 h-8 sm:w-10 sm:h-10 rounded-full flex items-center justify-center text-sm font-medium', 
              currentStep >= 3 ? 'bg-blue-600 text-white' : 'bg-gray-200 text-gray-500']">
              3
            </div>
          </div>
        </div>
      </div>

      <!-- Form Content -->
      <main class="flex-1 p-4 sm:p-6">
        <div class="max-w-4xl mx-auto">
          <!-- Step 1: Create New Record -->
          <div v-if="currentStep === 1">
            <h2 class="text-lg sm:text-xl font-bold text-gray-900 mb-4 sm:mb-6">Create New Record</h2>
            <div class="bg-white rounded-lg shadow-sm p-4 sm:p-6">
              <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 sm:gap-6">
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">Date received *</label>
                  <input type="text" placeholder="DD/MM/YYYY" class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-colors duration-200">
                </div>
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">Time received *</label>
                  <input type="text" value="15:00:00" class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-colors duration-200">
                </div>
                <div class="hidden lg:block"></div>
                
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">Customer title *</label>
                  <div class="relative">
                    <select class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent appearance-none transition-colors duration-200">
                      <option>Select title</option>
                      <option>Mr.</option>
                      <option>Mrs.</option>
                      <option>Ms.</option>
                      <option>Dr.</option>
                    </select>
                    <div class="absolute inset-y-0 right-0 flex items-center pr-3 pointer-events-none">
                      <svg class="w-4 h-4 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path>
                      </svg>
                    </div>
                  </div>
                </div>
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">Customer name</label>
                  <input type="text" class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-colors duration-200">
                </div>
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">First name</label>
                  <input type="text" class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-colors duration-200">
                </div>
                
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">Date of birth</label>
                  <input type="date" class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-colors duration-200">
                </div>
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">Sex</label>
                  <div class="relative">
                    <select class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent appearance-none transition-colors duration-200">
                      <option>Select sex</option>
                      <option>Male</option>
                      <option>Female</option>
                      <option>Other</option>
                    </select>
                    <div class="absolute inset-y-0 right-0 flex items-center pr-3 pointer-events-none">
                      <svg class="w-4 h-4 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path>
                      </svg>
                    </div>
                  </div>
                </div>
                <div class="hidden lg:block"></div>
              </div>
            </div>
          </div>

          <!-- Step 2: Judicial Case References -->
          <div v-if="currentStep === 2">
            <h2 class="text-lg sm:text-xl font-bold text-gray-900 mb-4 sm:mb-6">Judicial Case References</h2>
            <div class="bg-white rounded-lg shadow-sm p-4 sm:p-6">
              <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 sm:gap-6">
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">Name OPJ</label>
                  <div class="relative">
                    <select class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent appearance-none transition-colors duration-200">
                      <option>Select OPJ</option>
                    </select>
                    <div class="absolute inset-y-0 right-0 flex items-center pr-3 pointer-events-none">
                      <svg class="w-4 h-4 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path>
                      </svg>
                    </div>
                  </div>
                </div>
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">Service Police</label>
                  <input type="text" class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-colors duration-200">
                </div>
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">OPJ Grade</label>
                  <input type="text" class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-colors duration-200">
                </div>
                
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">PV Number</label>
                  <input type="text" class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-colors duration-200">
                </div>
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">Nationality</label>
                  <div class="relative">
                    <select class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent appearance-none transition-colors duration-200">
                      <option>Select nationality</option>
                    </select>
                    <div class="absolute inset-y-0 right-0 flex items-center pr-3 pointer-events-none">
                      <svg class="w-4 h-4 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path>
                      </svg>
                    </div>
                  </div>
                </div>
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">TGI of</label>
                  <div class="relative">
                    <select class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent appearance-none transition-colors duration-200">
                      <option>Select TGI</option>
                    </select>
                    <div class="absolute inset-y-0 right-0 flex items-center pr-3 pointer-events-none">
                      <svg class="w-4 h-4 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path>
                      </svg>
                    </div>
                  </div>
                </div>
                
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">Magistrate Name</label>
                  <div class="relative">
                    <select class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent appearance-none transition-colors duration-200">
                      <option>Select magistrate</option>
                    </select>
                    <div class="absolute inset-y-0 right-0 flex items-center pr-3 pointer-events-none">
                      <svg class="w-4 h-4 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path>
                      </svg>
                    </div>
                  </div>
                </div>
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">Magistrate Grade</label>
                  <div class="relative">
                    <select class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent appearance-none transition-colors duration-200">
                      <option>Select grade</option>
                    </select>
                    <div class="absolute inset-y-0 right-0 flex items-center pr-3 pointer-events-none">
                      <svg class="w-4 h-4 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path>
                      </svg>
                    </div>
                  </div>
                </div>
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">Prosecutor's office number</label>
                  <input type="text" class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-colors duration-200">
                </div>
                
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">Instruction number</label>
                  <input type="text" class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-colors duration-200">
                </div>
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">Justice identifier</label>
                  <input type="text" class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-colors duration-200">
                </div>
                <div class="hidden lg:block"></div>
              </div>
            </div>
          </div>

          <!-- Step 3: Seals and Sample Entry -->
          <div v-if="currentStep === 3">
            <h2 class="text-lg sm:text-xl font-bold text-gray-900 mb-4 sm:mb-6">Seals and Sample Entry</h2>
            <div class="bg-white rounded-lg shadow-sm p-4 sm:p-6">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 sm:gap-6">
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">Seal Number</label>
                  <input type="text" placeholder="Enter seal number" class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-colors duration-200">
                </div>
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">Seal Type</label>
                  <select class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-colors duration-200">
                    <option>Select seal type</option>
                    <option>Official</option>
                    <option>Security</option>
                    <option>Custom</option>
                  </select>
                </div>
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">Sample ID</label>
                  <input type="text" placeholder="Enter sample ID" class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-colors duration-200">
                </div>
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">Sample Type</label>
                  <select class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-colors duration-200">
                    <option>Select sample type</option>
                    <option>Blood</option>
                    <option>DNA</option>
                    <option>Fingerprint</option>
                    <option>Document</option>
                    <option>Other</option>
                  </select>
                </div>
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">Collection Date</label>
                  <input type="date" class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-colors duration-200">
                </div>
                <div>
                  <label class="block text-sm font-medium text-gray-700 mb-2">Collection Method</label>
                  <input type="text" placeholder="Enter collection method" class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-colors duration-200">
                </div>
                <div class="sm:col-span-2">
                  <label class="block text-sm font-medium text-gray-700 mb-2">Sample Description</label>
                  <textarea rows="4" placeholder="Enter sample description" class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-colors duration-200"></textarea>
                </div>
                <div class="sm:col-span-2">
                  <label class="block text-sm font-medium text-gray-700 mb-2">Additional Notes</label>
                  <textarea rows="3" placeholder="Enter any additional notes" class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-colors duration-200"></textarea>
                </div>
              </div>
            </div>
          </div>

          <!-- Navigation Buttons -->
          <div class="flex flex-col sm:flex-row justify-between gap-4 sm:gap-0 mt-6 sm:mt-8">
            <button 
              v-if="currentStep > 1"
              @click="previousStep"
              class="w-full sm:w-auto px-4 sm:px-6 py-3 sm:py-2 bg-green-600 text-white rounded-md hover:bg-green-700 transition-colors duration-200"
            >
              Previous
            </button>
            <div v-else class="w-full sm:w-auto"></div>
            
            <button 
              v-if="currentStep < 3"
              @click="nextStep"
              class="w-full sm:w-auto px-4 sm:px-6 py-3 sm:py-2 bg-blue-600 text-white rounded-md hover:bg-blue-700 transition-colors duration-200"
            >
              Next
            </button>
            <button 
              v-else
              @click="submitForm"
              class="w-full sm:w-auto px-4 sm:px-6 py-3 sm:py-2 bg-green-600 text-white rounded-md hover:bg-green-700 transition-colors duration-200"
            >
              Submit Record
            </button>
          </div>
        </div>
      </main>
    </div>
  </div>
</template>

<script>
export default {
  name: 'AddRecord',
  data() {
    return {
      currentStep: 1,
      sidebarExpanded: true
    }
  },
  methods: {
    nextStep() {
      if (this.currentStep < 3) {
        this.currentStep++
      }
    },
    previousStep() {
      if (this.currentStep > 1) {
        this.currentStep--
      }
    },
    submitForm() {
      // This would handle form submission in a real application
      alert('Record submitted successfully!')
    },
    toggleSidebar() {
      this.sidebarExpanded = !this.sidebarExpanded
    },
    navigateToDashboard() {
      this.$emit('navigate', 'dashboard')
    }
  }
}
</script> 