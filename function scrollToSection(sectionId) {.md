function scrollToSection(sectionId) {  
  document.getElementById(sectionId).scrollIntoView({  
    behavior: "smooth"  
  });  
}  
  
function showMessage() {  
  document.getElementById("message").innerText = "Thank you for visiting my portfolio!";  
}  
  
const themeBtn = document.getElementById("themeBtn");  
  
themeBtn.addEventListener("click", function () {  
  document.body.classList.toggle("dark-mode");  
});  
