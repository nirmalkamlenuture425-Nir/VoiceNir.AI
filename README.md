# VoiceNir.AI
AI Voice Generator and Text to Speech Website

function languageName(code) {
  try {
    const cleanCode = code.replace("_", "-").split("#")[0];
    return new Intl.DisplayNames(["en"], {
      type: "language"
    }).of(cleanCode);
  } catch (e) {
    return code;
  }
}

function loadVoices() {
  voices = synth.getVoices();

  const lang = document.getElementById("language");
  const previous = lang.value;

  const languages = [...new Set(
    voices.map(v => v.lang)
  )].sort();

  lang.innerHTML = "";

  languages.forEach(code => {
    const option = document.createElement("option");
    option.value = code;
    option.textContent = languageName(code) + " (" + code + ")";
    lang.appendChild(option);
  });

  if (languages.includes(previous)) {
    lang.value = previous;
  }

  updateVoices();
}
