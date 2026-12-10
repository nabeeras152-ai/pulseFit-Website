function showMessage() {
  document.getElementById("joinMsg").innerText = "Welcome to PulseFit! Start your fitness journey today";
}

function calculateBMI() {
  let w = document.getElementById("weight").value;
  let h = document.getElementById("height").value;
  if (w == "" || h == "") {
    document.getElementById("bmiResult").innerText = "Please enter weight and height";
    return;
  }
  let bmi = w / (h * h);
  document.getElementById("bmiResult").innerText = "Your BMI is: " + bmi.toFixed(2);
}

function submitForm(event) {
  event.preventDefault();
  document.getElementById("formMsg").innerText = "Thank you! Your message has been sent.";
}
