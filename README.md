// Global variables to store user data
let userData = {
    name: '',
    age: 0,
    condition: '',
    weight: 0,
    height: 0,
    activityLevel: '',
    medications: [],
    allergies: [],
    emergencyContacts: []
};

// Initialize the page
document.addEventListener('DOMContentLoaded', function() {
    showWelcomeModal();
    setupFormListeners();
});

function showWelcomeModal() {
    const modal = document.getElementById('welcome-modal');
    modal.style.display = 'block';
}

function setupFormListeners() {
    // Form submission
    document.getElementById('profile-setup-form').addEventListener('submit', function(e) {
        e.preventDefault();
        saveUserData();
        document.getElementById('welcome-modal').style.display = 'none';
        updateUI();
    });

    // Input validation
    document.getElementById('age').addEventListener('input', function(e) {
        const age = parseInt(e.target.value);
        if (age < 1) e.target.value = 1;
        if (age > 120) e.target.value = 120;
    });

    document.getElementById('weight').addEventListener('input', function(e) {
        const weight = parseFloat(e.target.value);
        if (weight < 20) e.target.value = 20;
        if (weight > 300) e.target.value = 300;
    });

    document.getElementById('height').addEventListener('input', function(e) {
        const height = parseInt(e.target.value);
        if (height < 50) e.target.value = 50;
        if (height > 250) e.target.value = 250;
    });
}

function nextStep(currentStep) {
    // Validate current step
    if (!validateStep(currentStep)) return;

    // Update progress dots
    document.querySelectorAll('.dot').forEach(dot => dot.classList.remove('active'));
    document.querySelector(.dot[data-step="${currentStep + 1}"]).classList.add('active');

    // Change form step
    document.querySelector([data-step="${currentStep}"]).style.display = 'none';
    document.querySelector([data-step="${currentStep + 1}"]).style.display = 'block';
}

function saveAndComplete() {
    if (!validateStep(4)) return; // Validate final step

    // Save the data
    saveUserData();

    // Show success confirmation
    const saveConfirmation = document.getElementById('save-confirmation');
    saveConfirmation.style.display = 'block';
}

function closeConfirmation() {
    // Hide confirmation modal
    document.getElementById('save-confirmation').style.display = 'none';
    
    // Hide welcome modal
    document.getElementById('welcome-modal').style.display = 'none';
    
    // Show dashboard
    document.getElementById('dashboard').style.display = 'block';
    
    // Update dashboard with saved data
    updateDashboard();
}

function prevStep(currentStep) {
    document.querySelector([data-step="${currentStep}"]).style.display = 'none';
    document.querySelector([data-step="${currentStep - 1}"]).style.display = 'block';
}

function validateStep(step) {
    switch(step) {
        case 1:
            const name = document.getElementById('name').value;
            const age = document.getElementById('age').value;
            const condition = document.getElementById('condition').value;
            if (!name || !age || !condition) {
                alert('Please fill in all required fields');
                return false;
            }
            return true;
        case 2:
            // Physical metrics are optional
            return true;
        case 3:
            // Medications and allergies are optional
            return true;
        default:
            return true;
    }
}

function addMedication() {
    const list = document.getElementById('medications-list');
    const newInput = document.createElement('div');
    newInput.className = 'input-group';
    newInput.innerHTML = `
        <input type="text" placeholder="Enter medication name">
        <button type="button" class="add-btn" onclick="removeMedication(this)">
            <i class="fas fa-minus"></i>
        </button>
    `;
    list.appendChild(newInput);
}

function removeMedication(btn) {
    btn.parentElement.remove();
}

function addAllergy() {
    const list = document.getElementById('allergies-list');
    const newInput = document.createElement('div');
    newInput.className = 'input-group';
    newInput.innerHTML = `
        <input type="text" placeholder="Enter allergy">
        <button type="button" class="add-btn" onclick="removeAllergy(this)">
            <i class="fas fa-minus"></i>
        </button>
    `;
    list.appendChild(newInput);
}

function removeAllergy(btn) {
    btn.parentElement.remove();
}

function addEmergencyContact() {
    const list = document.getElementById('emergency-contacts-list');
    const newContact = document.createElement('div');
    newContact.className = 'contact-group';
    newContact.innerHTML = `
        <input type="text" placeholder="Contact Name">
        <input type="tel" placeholder="Phone Number">
        <select>
            <option value="family">Family</option>
            <option value="friend">Friend</option>
            <option value="doctor">Doctor</option>
        </select>
        <button type="button" class="add-btn" onclick="removeEmergencyContact(this)">
            <i class="fas fa-minus"></i>
        </button>
    `;
    list.appendChild(newContact);
}

function removeEmergencyContact(btn) {
    btn.parentElement.remove();
}

function saveUserData() {
    userData = {
        name: document.getElementById('name').value,
        age: parseInt(document.getElementById('age').value),
        condition: document.getElementById('condition').value,
        weight: parseFloat(document.getElementById('weight').value) || 0,
        height: parseFloat(document.getElementById('height').value) || 0,
        activityLevel: document.getElementById('activity').value,
        medications: Array.from(document.querySelectorAll('#medications-list input[type="text"]'))
            .map(input => input.value)
            .filter(value => value.trim() !== ''),
        allergies: Array.from(document.querySelectorAll('#allergies-list input[type="text"]'))
            .map(input => input.value)
            .filter(value => value.trim() !== ''),
        emergencyContacts: Array.from(document.querySelectorAll('.contact-group')).map(group => ({
            name: group.querySelector('input[type="text"]').value,
            phone: group.querySelector('input[type="tel"]').value,
            relation: group.querySelector('select').value
        })).filter(contact => contact.name && contact.phone)
    };

    // Hide welcome modal and show dashboard
    document.getElementById('welcome-modal').style.display = 'none';
    document.getElementById('dashboard').style.display = 'block';

    // Update the dashboard with user data
    updateDashboard();

    // Save to localStorage for persistence
    localStorage.setItem('healthPlusUserData', JSON.stringify(userData));
}

function updateDashboard() {
    // Update profile information
    document.getElementById('user-name').textContent = userData.name;
    document.getElementById('user-age').textContent = userData.age;
    document.getElementById('user-condition').textContent = userData.condition;
    document.getElementById('activity-level').textContent = userData.activityLevel;

    // Calculate and display BMI
    if (userData.weight > 0 && userData.height > 0) {
        const bmi = (userData.weight / ((userData.height/100) * (userData.height/100))).toFixed(1);
        document.getElementById('user-bmi').textContent = bmi;
    }

    // Update health metrics
    document.getElementById('weight-value').textContent = userData.weight + ' kg';
    document.getElementById('height-value').textContent = userData.height + ' cm';
    document.getElementById('activity-value').textContent = userData.activityLevel;

    // Update medications list
    const medList = document.getElementById('medication-list');
    medList.innerHTML = userData.medications.map(med => `
        <div class="medication-item">
            <i class="fas fa-pills"></i>
            <span>${med}</span>
            <div class="med-times">
                <span class="time">8:00 AM</span>
                <span class="time">8:00 PM</span>
            </div>
        </div>
    `).join('') || '<p>No medications listed</p>';

    // Update emergency contacts
    const emergencyList = document.getElementById('emergency-list');
    emergencyList.innerHTML = userData.emergencyContacts.map(contact => `
        <div class="contact-item">
            <i class="fas fa-user-circle"></i>
            <div class="contact-info">
                <strong>${contact.name}</strong>
                <span>${contact.phone}</span>
                <span class="relation">${contact.relation}</span>
            </div>
        </div>
    `).join('') || '<p>No emergency contacts listed</p>';

    // Set up medication reminders
    const reminders = document.getElementById('med-reminders');
    if (userData.medications.length > 0) {
        reminders.innerHTML = `
            <li><i class="fas fa-clock"></i> Morning medications at 8:00 AM</li>
            <li><i class="fas fa-clock"></i> Evening medications at 8:00 PM</li>
        `;
    } else {
        reminders.innerHTML = '<li>No medication reminders</li>';
    }
}

// Check for existing user data on page load
document.addEventListener('DOMContentLoaded', function() {
    const savedData = localStorage.getItem('healthPlusUserData');
    if (savedData) {
        userData = JSON.parse(savedData);
        document.getElementById('welcome-modal').style.display = 'none';
        document.getElementById('dashboard').style.display = 'block';
        updateDashboard();
    } else {
        showWelcomeModal();
    }
    setupFormListeners();
});

function loadUserData() {
    // This would normally fetch data from the backend
    userData = {
        name: 'John Doe',
        age: 35,
        condition: 'diabetes',
        weight: 75,
        height: 175,
        activityLevel: 'moderate',
        medications: ['Metformin 500mg', 'Vitamin D 1000IU'],
        emergencyContacts: [
            'Jane Doe (Spouse) at (555) 123-4567',
            'Dr. Smith (GP) at (555) 987-6543'
        ]
    };
}

function updateUI() {
    // Update profile information
    document.getElementById('user-name').textContent = userData.name;
    document.getElementById('user-age').textContent = userData.age;
    document.getElementById('user-condition').textContent = userData.condition;
    document.getElementById('activity-level').textContent = userData.activityLevel;

    // Calculate and display BMI
    if (userData.weight && userData.height) {
        const bmi = (userData.weight / ((userData.height/100) * (userData.height/100))).toFixed(1);
        document.getElementById('user-bmi').textContent = bmi;
    }

    // Update health metrics
    document.getElementById('weight-value').textContent = userData.weight + ' kg';
    document.getElementById('height-value').textContent = userData.height + ' cm';
    document.getElementById('activity-value').textContent = userData.activityLevel;

    // Update medication list
    const medList = document.getElementById('medication-list');
    medList.innerHTML = userData.medications.map(med => 
        <div class="medication-item">${med}</div>
    ).join('');

    // Update emergency contacts
    const emergencyList = document.getElementById('emergency-list');
    emergencyList.innerHTML = userData.emergencyContacts.map(contact => 
        <li>${contact}</li>
    ).join('');
}

function showAIAdvice(type) {
    const modal = document.getElementById('ai-modal');
    const modalTitle = document.getElementById('modal-title');
    const modalContent = document.getElementById('modal-content');
    
    modal.style.display = 'block';
    
    switch(type) {
        case 'medication':
            modalTitle.textContent = 'AI Medication Analysis';
            modalContent.innerHTML = generateMedicationAdvice();
            break;
        case 'diet':
            modalTitle.textContent = 'AI Diet Plan';
            modalContent.innerHTML = generateDietPlan();
            break;
        case 'training':
            modalTitle.textContent = 'AI Training Program';
            modalContent.innerHTML = generateTrainingPlan();
            break;
    }
}

function generateMedicationAdvice() {
    let advice = `<div class="ai-advice">
        <p>Hello ${userData.name}, here's your medication analysis:</p>`;
    
    if (userData.medications.length === 0) {
        advice += `<p>No medications currently listed. Would you like to:</p>
            <ul>
                <li>Schedule a medication review</li>
                <li>Learn about potential medications for ${userData.condition}</li>
            </ul>`;
    } else {
        advice += `<h3>Current Medications:</h3>
            <ul>`;
        userData.medications.forEach(med => {
            advice += `<li>
                <strong>${med}</strong>
                <ul>
                    <li>Take with meals to maximize absorption</li>
                    <li>No known conflicts with other medications</li>
                    <li>Maintain regular schedule</li>
                </ul>
            </li>`;
        });
        advice += </ul>;
    }
    return advice + '</div>';
}

function generateDietPlan() {
    const bmi = userData.weight && userData.height ? 
        (userData.weight / ((userData.height/100) * (userData.height/100))).toFixed(1) : null;
    
    let plan = `<div class="ai-advice">
        <p>Customized diet plan for your ${userData.condition} condition:</p>`;
    
    if (bmi) {
        plan += `<p>Your BMI: ${bmi}</p>
        <p>Focus: ${bmi < 18.5 ? 'Healthy weight gain' : 
                   bmi < 25 ? 'Maintain healthy weight' : 
                   'Gradual weight management'}</p>`;
    }
    
    plan += `<h3>Recommended Diet:</h3>
        <ul>
            <li>Breakfast: High-fiber cereals, eggs, or Greek yogurt</li>
            <li>Lunch: Lean proteins with complex carbs</li>
            <li>Dinner: Fish or chicken with plenty of vegetables</li>
        </ul>`;
    
    return plan + '</div>';
}

function generateTrainingPlan() {
    let plan = `<div class="ai-advice">
        <p>Exercise plan designed for ${userData.condition} management:</p>
        <h3>Weekly Schedule:</h3>`;
    
    if (userData.condition === 'diabetes') {
        plan += `<ul>
            <li>Cardio: 30 minutes walking, 5 days/week</li>
            <li>Strength Training: Light weights, 2-3 times/week</li>
            <li>Important: Check blood sugar before and after exercise</li>
        </ul>`;
    } else {
        plan += `<ul>
            <li>Cardio: 30 minutes moderate activity, 5 days/week</li>
            <li>Strength Training: Body weight exercises, 2-3 times/week</li>
            <li>Flexibility: Daily stretching routine</li>
        </ul>`;
    }
    
    return plan + '</div>';
}

// Emergency SOS Functions
function confirmSOS() {
    document.getElementById('sos-modal').style.display = 'block';
}

function triggerSOS() {
    const confirmation = document.getElementById('sos-confirm').value;
    if (confirmation.toUpperCase() === 'SOS') {
        alert('Emergency services have been notified. Help is on the way.');
        // Here you would typically make an API call to the backend
        document.getElementById('sos-modal').style.display = 'none';
    } else {
        alert('Please type "SOS" to confirm emergency services');
    }
}

function cancelSOS() {
    document.getElementById('sos-modal').style.display = 'none';
}

// Modal close functionality
document.querySelectorAll('.close, .modal').forEach(element => {
    element.addEventListener('click', function(e) {
        if (e.target === this) {
            document.getElementById('ai-modal').style.display = 'none';
            document.getElementById('sos-modal').style.display = 'none';
        }
    });
});
