import { useState, useEffect } from "react";

const TELEBIRR_NUMBER = "0919995409";

const ALL_QUESTIONS = {
  Mechanics: [
    { q: "A ball is thrown vertically upward with an initial velocity of 20 m/s. What is the maximum height reached? (g = 10 m/s²)", options: ["10 m", "20 m", "40 m", "5 m"], answer: 1, explanation: "Using v² = u² − 2gh, at max height v=0: h = u²/2g = 400/20 = 20 m." },
    { q: "Which of the following is a vector quantity?", options: ["Speed", "Mass", "Temperature", "Velocity"], answer: 3, explanation: "Velocity has both magnitude and direction, making it a vector. Speed, mass, and temperature are scalars." },
    { q: "Newton's 3rd Law states that:", options: ["F=ma", "Every action has an equal and opposite reaction", "Objects at rest stay at rest", "Force equals rate of change of momentum"], answer: 1, explanation: "Newton's Third Law: for every action force, there is an equal and opposite reaction force." },
    { q: "A car accelerates from 0 to 30 m/s in 6 seconds. What is the acceleration?", options: ["3 m/s²", "5 m/s²", "180 m/s²", "0.2 m/s²"], answer: 1, explanation: "a = Δv/t = (30-0)/6 = 5 m/s²" },
    { q: "The unit of work done is:", options: ["Watt", "Newton", "Joule", "Pascal"], answer: 2, explanation: "Work = Force × displacement, measured in Joules (J = N·m)." },
    { q: "An object moves in a circle at constant speed. Its acceleration is:", options: ["Zero", "Tangential", "Directed toward the center", "Directed away from center"], answer: 2, explanation: "Centripetal acceleration always points toward the center of the circular path." },
    { q: "The momentum of a 5 kg object moving at 4 m/s is:", options: ["1.25 kg·m/s", "20 kg·m/s", "9 kg·m/s", "0.8 kg·m/s"], answer: 1, explanation: "Momentum p = mv = 5 × 4 = 20 kg·m/s" },
    { q: "Which law explains why a rocket moves forward when exhaust is ejected backward?", options: ["Newton's First Law", "Newton's Second Law", "Newton's Third Law", "Law of Gravitation"], answer: 2, explanation: "Newton's Third Law: the exhaust force back equals the thrust force forward." },
    { q: "The gravitational potential energy of a 2 kg object at height 10 m is (g=10 m/s²):", options: ["20 J", "200 J", "2000 J", "100 J"], answer: 1, explanation: "PE = mgh = 2 × 10 × 10 = 200 J" },
    { q: "A projectile launched horizontally has what vertical initial velocity?", options: ["Equal to horizontal velocity", "Zero", "g", "Depends on mass"], answer: 1, explanation: "Horizontal launch means the initial vertical component of velocity is zero." },
  ],
  "Fluid Mechanics": [
    { q: "Archimedes' principle states that the buoyant force equals:", options: ["Weight of the object", "Volume of fluid displaced", "Weight of fluid displaced", "Density of the object"], answer: 2, explanation: "The buoyant force equals the weight of the fluid displaced by the submerged object." },
    { q: "Pascal's principle states that pressure applied to a confined fluid is:", options: ["Absorbed by the walls", "Transmitted equally in all directions", "Reduced with depth", "Only transmitted upward"], answer: 1, explanation: "Pascal's principle: pressure change in a confined fluid transmits equally in all directions." },
    { q: "The SI unit of pressure is:", options: ["Bar", "Atmosphere", "Pascal", "Torr"], answer: 2, explanation: "The SI unit of pressure is the Pascal (Pa = N/m²)." },
    { q: "Bernoulli's equation relates to:", options: ["Fluid density and temperature", "Pressure, velocity, and height in fluid flow", "Viscosity and temperature", "Fluid weight and volume"], answer: 1, explanation: "Bernoulli's equation: P + ½ρv² + ρgh = constant, relating pressure, velocity, and height." },
    { q: "A fluid that flows without viscosity is called:", options: ["Compressible fluid", "Ideal fluid", "Non-Newtonian fluid", "Viscous fluid"], answer: 1, explanation: "An ideal (perfect) fluid has zero viscosity and is incompressible." },
    { q: "Gauge pressure is:", options: ["Absolute pressure + atmospheric pressure", "Absolute pressure − atmospheric pressure", "Always negative", "Equal to atmospheric pressure"], answer: 1, explanation: "Gauge pressure = absolute pressure − atmospheric pressure." },
    { q: "In a Venturi tube, where velocity is greatest, pressure is:", options: ["Greatest", "Least", "Equal throughout", "Depends on fluid"], answer: 1, explanation: "By Bernoulli's equation, higher velocity → lower pressure (Venturi effect)." },
    { q: "The continuity equation for fluid flow states:", options: ["Pressure is constant", "A₁v₁ = A₂v₂", "Density always changes", "Temperature is constant"], answer: 1, explanation: "Continuity: A₁v₁ = A₂v₂ — mass flow rate is conserved in steady flow." },
    { q: "Surface tension is caused by:", options: ["Gravity acting on the surface", "Cohesive forces between surface molecules", "Atmospheric pressure", "Buoyancy"], answer: 1, explanation: "Surface tension arises from cohesive intermolecular forces at the liquid surface." },
    { q: "Viscosity of a fluid is a measure of its:", options: ["Density", "Resistance to flow", "Buoyancy", "Surface tension"], answer: 1, explanation: "Viscosity measures a fluid's internal resistance to flow (friction between layers)." },
  ],
  Electromagnetics: [
    { q: "Faraday's law of electromagnetic induction states that induced EMF is proportional to:", options: ["Current in the circuit", "Rate of change of magnetic flux", "Resistance of the conductor", "Charge on the capacitor"], answer: 1, explanation: "Faraday's law: EMF = −dΦ/dt; induced EMF equals the rate of change of magnetic flux." },
    { q: "The force on a current-carrying conductor in a magnetic field is given by:", options: ["F = qE", "F = BIL", "F = mv²/r", "F = εA"], answer: 1, explanation: "F = BIL sinθ, where B is field, I is current, and L is the length of conductor in the field." },
    { q: "Lenz's law is a statement of:", options: ["Conservation of charge", "Conservation of energy", "Conservation of momentum", "Conservation of mass"], answer: 1, explanation: "Lenz's law (the negative sign in Faraday's law) reflects conservation of energy." },
    { q: "A transformer increases voltage. This means:", options: ["Primary turns > secondary turns", "Primary turns < secondary turns", "Equal turns on both sides", "Turns ratio doesn't matter"], answer: 1, explanation: "Step-up transformer: Vs/Vp = Ns/Np; more secondary turns → higher output voltage." },
    { q: "Maxwell's equations unify:", options: ["Mechanics and thermodynamics", "Electricity and magnetism", "Gravity and electricity", "Optics and mechanics"], answer: 1, explanation: "Maxwell's four equations form the complete unified theory of electromagnetism." },
    { q: "The unit of magnetic flux is:", options: ["Tesla", "Weber", "Henry", "Farad"], answer: 1, explanation: "Magnetic flux Φ is measured in Webers (Wb). Tesla is flux density (Wb/m²)." },
    { q: "Self-inductance opposes:", options: ["Steady current flow", "Changes in current through the coil", "Voltage across the coil", "Resistance of the coil"], answer: 1, explanation: "Self-inductance (back-EMF) opposes any change in current through the inductor." },
    { q: "Mutual inductance between two coils depends on:", options: ["Their resistance", "Their geometric relationship and number of turns", "Applied voltage only", "Current only"], answer: 1, explanation: "Mutual inductance depends on geometry, number of turns, and how closely magnetic fields are coupled." },
    { q: "The direction of induced current can be determined using:", options: ["Ampere's law", "Lenz's law", "Coulomb's law", "Ohm's law"], answer: 1, explanation: "Lenz's law tells us the induced current opposes the flux change that caused it." },
    { q: "An alternating current generator works on the principle of:", options: ["Electrostatics", "Electromagnetic induction", "Photoelectric effect", "Thermoelectric effect"], answer: 1, explanation: "AC generators use electromagnetic induction — rotating coils in a magnetic field induce AC current." },
  ],
  Electronics: [
    { q: "A diode allows current to flow in:", options: ["Both directions equally", "One direction only", "No direction at all", "Only AC direction"], answer: 1, explanation: "A diode is a one-way valve for current — it conducts in forward bias only." },
    { q: "In an NPN transistor, the base current controls:", options: ["Base-emitter voltage", "Collector current", "Emitter resistance", "Supply voltage"], answer: 1, explanation: "In an NPN transistor, small base current controls (amplifies) the larger collector current." },
    { q: "A full-wave rectifier uses:", options: ["One diode", "Two or four diodes", "One capacitor only", "Only resistors"], answer: 1, explanation: "Full-wave rectification uses 2 diodes (center-tap) or 4 diodes (bridge) to use both half-cycles." },
    { q: "The function of a capacitor in a filter circuit is to:", options: ["Amplify the signal", "Smooth out voltage ripple", "Block DC current", "Convert AC to DC"], answer: 1, explanation: "A smoothing capacitor charges during peaks and discharges between them, reducing ripple." },
    { q: "An op-amp in inverting configuration with Rf=100kΩ and Rin=10kΩ has gain:", options: ["+10", "−10", "+0.1", "−100"], answer: 1, explanation: "Inverting gain = −Rf/Rin = −100k/10k = −10." },
    { q: "A logic gate that gives output 1 only when all inputs are 1 is:", options: ["OR gate", "AND gate", "NOT gate", "XOR gate"], answer: 1, explanation: "AND gate: output is 1 only when ALL inputs are 1; otherwise output is 0." },
    { q: "The threshold voltage of silicon diode is approximately:", options: ["0.1 V", "0.7 V", "1.2 V", "5 V"], answer: 1, explanation: "Silicon diodes have a forward voltage drop (threshold) of approximately 0.6–0.7 V." },
    { q: "MOSFET stands for:", options: ["Metal Oxide Semiconductor Field Effect Transistor", "Modulated Output Signal Field Effect Terminal", "Multiple Output Switch FET", "Micro Oscillator Semiconductor FET"], answer: 0, explanation: "MOSFET = Metal-Oxide-Semiconductor Field-Effect Transistor, a key component in modern ICs." },
    { q: "What does LED stand for?", options: ["Light Emitting Diode", "Low Energy Device", "Linear Electrical Device", "Light Energy Detector"], answer: 0, explanation: "LED = Light-Emitting Diode; it emits light when forward biased due to electron-hole recombination." },
    { q: "Zener diodes are primarily used for:", options: ["Amplification", "Voltage regulation", "Rectification", "Signal generation"], answer: 1, explanation: "Zener diodes operate in reverse breakdown to maintain a constant reference voltage." },
  ],
  "Electricity & Magnetism": [
    { q: "Ohm's Law states that V =", options: ["IR", "I/R", "I²R", "R/I"], answer: 0, explanation: "Ohm's Law: V = IR, where V is voltage, I is current, and R is resistance." },
    { q: "The unit of electric charge is:", options: ["Ampere", "Volt", "Coulomb", "Ohm"], answer: 2, explanation: "Electric charge is measured in Coulombs (C). 1 C = charge of ~6.24×10¹⁸ electrons." },
    { q: "Two parallel conductors carrying currents in the same direction:", options: ["Repel each other", "Attract each other", "Have no force", "Depend on current magnitude only"], answer: 1, explanation: "Parallel currents in the same direction create attractive magnetic forces between conductors." },
    { q: "Coulomb's law: the force between charges is proportional to:", options: ["Sum of charges", "Product of charges divided by square of distance", "Distance between charges", "Difference in charges"], answer: 1, explanation: "F = kq₁q₂/r²: force is proportional to product of charges and inversely proportional to r²." },
    { q: "Resistors connected in series have:", options: ["Same voltage across each", "Same current through each", "Combined resistance less than smallest", "Independent currents"], answer: 1, explanation: "In series, the same current flows through all resistors; voltages add up." },
    { q: "The magnetic field around a straight current-carrying wire forms:", options: ["Straight lines parallel to wire", "Concentric circles around the wire", "Radial lines from the wire", "A uniform field"], answer: 1, explanation: "Using the right-hand rule, B-field lines form concentric circles around a current-carrying wire." },
    { q: "Electric field lines point from:", options: ["Negative to positive charge", "Positive to negative charge", "Perpendicular to the charge", "High potential to low potential for negative charges"], answer: 1, explanation: "Electric field lines point away from positive charges and toward negative charges." },
    { q: "The capacitance of a parallel plate capacitor is increased by:", options: ["Increasing plate separation", "Decreasing plate area", "Inserting a dielectric material", "Reducing the dielectric"], answer: 2, explanation: "C = εA/d; inserting a dielectric (ε > ε₀) increases capacitance." },
    { q: "The work done in moving a charge through a potential difference V is:", options: ["W = V/q", "W = qV", "W = q/V", "W = q²V"], answer: 1, explanation: "W = qV; work done equals charge times potential difference." },
    { q: "The SI unit of magnetic field strength (flux density) is:", options: ["Weber", "Tesla", "Henry", "Gauss"], answer: 1, explanation: "Magnetic flux density B is measured in Tesla (T = Wb/m²) in SI units." },
  ],
  "Simple Machines": [
    { q: "The mechanical advantage of a simple machine is defined as:", options: ["Output force / Input force", "Input force / Output force", "Work output / Work input", "Velocity ratio / Efficiency"], answer: 0, explanation: "MA = Output force / Input force — how much the machine multiplies force." },
    { q: "A lever of the first class has the fulcrum:", options: ["At one end", "Between the effort and the load", "At the load end", "Between load and output"], answer: 1, explanation: "First-class lever: fulcrum is between effort and load (e.g., seesaw, scissors)." },
    { q: "Which of the following is a second-class lever?", options: ["Scissors", "Tweezers", "Wheelbarrow", "Fishing rod"], answer: 2, explanation: "Wheelbarrow is a 2nd-class lever: load is between fulcrum (wheel) and effort (handles)." },
    { q: "The velocity ratio of a pulley system with 4 pulleys is:", options: ["1", "2", "4", "8"], answer: 2, explanation: "VR = number of rope segments supporting the load; for a 4-pulley block & tackle, VR = 4." },
    { q: "An inclined plane reduces the:", options: ["Work needed", "Distance needed", "Force needed to lift an object", "Energy needed"], answer: 2, explanation: "An inclined plane spreads the lift over a longer distance, reducing required force (not work)." },
    { q: "A screw is essentially an inclined plane wrapped around a:", options: ["Lever", "Wheel", "Cylinder", "Pulley"], answer: 2, explanation: "A screw is an inclined plane (wedge) wrapped helically around a cylinder." },
    { q: "Efficiency of a machine is defined as:", options: ["MA × VR", "Useful work output / Total work input × 100%", "Input power / Output power", "Force × Distance"], answer: 1, explanation: "Efficiency = (Useful output / Total input) × 100%; always less than 100% due to friction." },
    { q: "A wheel and axle machine: the wheel has radius 30 cm, axle radius 5 cm. MA =", options: ["3", "6", "0.17", "35"], answer: 1, explanation: "MA = wheel radius / axle radius = 30/5 = 6." },
    { q: "A fixed pulley changes:", options: ["Both force and direction", "Force magnitude only", "Direction of force only", "Neither force nor direction"], answer: 2, explanation: "A single fixed pulley only redirects force; it doesn't provide mechanical advantage." },
    { q: "In simple machines, friction always:", options: ["Increases efficiency", "Decreases efficiency", "Has no effect", "Increases mechanical advantage"], answer: 1, explanation: "Friction converts useful energy to heat, reducing the efficiency of all simple machines." },
  ],
  "Electromagnetic Waves": [
    { q: "Electromagnetic waves in a vacuum travel at:", options: ["3×10⁶ m/s", "3×10⁸ m/s", "3×10¹⁰ m/s", "Depends on wavelength"], answer: 1, explanation: "All EM waves travel at c = 3×10⁸ m/s in vacuum, regardless of frequency." },
    { q: "Which EM wave has the highest frequency?", options: ["Radio waves", "Visible light", "X-rays", "Gamma rays"], answer: 3, explanation: "Gamma rays have the highest frequency (>10¹⁹ Hz) and energy in the EM spectrum." },
    { q: "EM waves are:", options: ["Longitudinal mechanical waves", "Transverse mechanical waves", "Transverse non-mechanical waves", "Longitudinal non-mechanical waves"], answer: 2, explanation: "EM waves are transverse waves that don't require a medium — they propagate through vacuum." },
    { q: "The relationship c = fλ means:", options: ["Speed = frequency × wavelength", "Speed = frequency / wavelength", "Frequency = speed × wavelength", "Wavelength = speed × frequency"], answer: 0, explanation: "c = fλ: wave speed equals frequency times wavelength." },
    { q: "Which EM wave is used for medical imaging (bone scans)?", options: ["Radio waves", "Microwaves", "Infrared", "X-rays"], answer: 3, explanation: "X-rays penetrate soft tissue but are absorbed by dense bone, creating imaging contrast." },
    { q: "Infrared waves are associated with:", options: ["Visible light", "Thermal radiation/heat", "Ionizing radiation", "Cell phone signals"], answer: 1, explanation: "Infrared (heat) radiation is emitted by warm objects; detected as warmth on skin." },
    { q: "The ozone layer absorbs most of the sun's:", options: ["Infrared radiation", "Visible light", "Ultraviolet radiation", "Radio waves"], answer: 2, explanation: "The ozone layer (O₃) absorbs harmful UV-B and UV-C ultraviolet radiation from the Sun." },
    { q: "Microwaves are used in cooking because they:", options: ["Have high ionizing energy", "Cause water molecules to vibrate and heat food", "Reflect off food surfaces", "Absorb into metal containers"], answer: 1, explanation: "Microwaves (~2.45 GHz) cause water molecules to rotate, generating heat through friction." },
    { q: "Which EM wave has the longest wavelength?", options: ["Gamma rays", "Visible light", "Microwaves", "Radio waves"], answer: 3, explanation: "Radio waves have the longest wavelengths (1 mm to 100 km) in the EM spectrum." },
    { q: "Polarization of EM waves proves they are:", options: ["Longitudinal", "Transverse", "Scalar", "Sound-based"], answer: 1, explanation: "Only transverse waves can be polarized; polarization restricts oscillation to one plane." },
  ],
};

const FREE_LIMIT = 5;
const PRICE = "50 ETB";

function shuffle(arr) {
  const a = [...arr];
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}

function buildFreeSet() {
  const topics = Object.keys(ALL_QUESTIONS);
  const pool = [];
  topics.forEach(t => ALL_QUESTIONS[t].forEach((q, i) => pool.push({ ...q, topic: t, id: `${t}-${i}` })));
  return shuffle(pool).slice(0, FREE_LIMIT);
}

function buildFullSet() {
  const pool = [];
  Object.keys(ALL_QUESTIONS).forEach(t =>
    ALL_QUESTIONS[t].forEach((q, i) => pool.push({ ...q, topic: t, id: `${t}-${i}` }))
  );
  return shuffle(pool);
}

const TOPIC_COLORS = {
  Mechanics: "#1D9E75",
  "Fluid Mechanics": "#378ADD",
  Electromagnetics: "#7F77DD",
  Electronics: "#D85A30",
  "Electricity & Magnetism": "#D4537E",
  "Simple Machines": "#BA7517",
  "Electromagnetic Waves": "#639922",
};

export default function App() {
  const [screen, setScreen] = useState("home"); // home | quiz | result | payment | payconfirm | fullquiz
  const [questions, setQuestions] = useState([]);
  const [current, setCurrent] = useState(0);
  const [selected, setSelected] = useState(null);
  const [answers, setAnswers] = useState([]);
  const [showExplanation, setShowExplanation] = useState(false);
  const [isPremium, setIsPremium] = useState(false);
  const [payRef, setPayRef] = useState("");
  const [filterTopic, setFilterTopic] = useState("All");
  const [fullAnswers, setFullAnswers] = useState({});
  const [fullShow, setFullShow] = useState({});

  const startFreeQuiz = () => {
    setQuestions(buildFreeSet());
    setCurrent(0);
    setSelected(null);
    setAnswers([]);
    setShowExplanation(false);
    setScreen("quiz");
  };

  const startFullQuiz = () => {
    setQuestions(buildFullSet());
    setCurrent(0);
    setSelected(null);
    setAnswers([]);
    setShowExplanation(false);
    setScreen("fullquiz");
  };

  const handleSelect = (idx) => {
    if (selected !== null) return;
    setSelected(idx);
    setShowExplanation(true);
    setAnswers(prev => [...prev, { q: questions[current], chosen: idx }]);
  };

  const handleNext = () => {
    if (current + 1 < questions.length) {
      setCurrent(c => c + 1);
      setSelected(null);
      setShowExplanation(false);
    } else {
      setScreen("result");
    }
  };

  const score = answers.filter(a => a.chosen === a.q.answer).length;

  const handlePayment = () => {
    const ref = "PHY" + Math.random().toString(36).substring(2, 8).toUpperCase();
    setPayRef(ref);
    setScreen("payment");
  };

  const confirmPayment = () => {
    setIsPremium(true);
    setScreen("payconfirm");
  };

  const filteredTopicQuestions = filterTopic === "All"
    ? buildFullSet()
    : ALL_QUESTIONS[filterTopic]?.map((q, i) => ({ ...q, topic: filterTopic, id: `${filterTopic}-${i}` })) || [];

  // Styles
  const colors = {
    bg: "#0a0e1a",
    card: "#111827",
    border: "#1e2a3a",
    accent: "#4f9cf9",
    gold: "#f0a500",
    text: "#e8edf4",
    muted: "#7a8899",
    success: "#1fb884",
    error: "#e05c5c",
    purple: "#7f77dd",
  };

  const s = {
    app: { minHeight: "100vh", background: colors.bg, color: colors.text, fontFamily: "'Georgia', 'Times New Roman', serif", padding: "0 0 60px" },
    header: { background: "linear-gradient(135deg, #0d1b2e 0%, #1a0a2e 50%, #0d1b2e 100%)", borderBottom: `1px solid ${colors.border}`, padding: "24px 20px", textAlign: "center" },
    logo: { fontSize: 13, letterSpacing: 6, color: colors.gold, textTransform: "uppercase", marginBottom: 8, fontFamily: "monospace" },
    title: { fontSize: 28, fontWeight: 700, color: colors.text, margin: "0 0 4px", fontFamily: "'Georgia', serif" },
    subtitle: { fontSize: 14, color: colors.muted, letterSpacing: 2 },
    container: { maxWidth: 720, margin: "0 auto", padding: "32px 20px" },
    card: { background: colors.card, border: `1px solid ${colors.border}`, borderRadius: 16, padding: "28px 28px", marginBottom: 20 },
    btn: { display: "inline-block", padding: "14px 32px", borderRadius: 10, fontWeight: 600, fontSize: 15, cursor: "pointer", border: "none", transition: "all 0.2s", fontFamily: "'Georgia', serif" },
    btnPrimary: { background: colors.accent, color: "#fff" },
    btnGold: { background: "linear-gradient(135deg, #f0a500, #d4880a)", color: "#000" },
    btnOutline: { background: "transparent", color: colors.accent, border: `1.5px solid ${colors.accent}` },
    tag: { display: "inline-block", padding: "3px 10px", borderRadius: 20, fontSize: 12, fontWeight: 600, letterSpacing: 1 },
    progress: { height: 6, background: colors.border, borderRadius: 3, marginBottom: 24, overflow: "hidden" },
  };

  // ── HOME ──
  if (screen === "home") {
    const topics = Object.keys(ALL_QUESTIONS);
    const total = Object.values(ALL_QUESTIONS).reduce((a, b) => a + b.length, 0);
    return (
      <div style={s.app}>
        <div style={s.header}>
          <div style={s.logo}>Ethiopian Physics Institute</div>
          <h1 style={s.title}>⚛ Physics Mastery Exam</h1>
          <div style={s.subtitle}>Multiple Choice · Answers · Explanations</div>
        </div>
        <div style={s.container}>
          <div style={{ ...s.card, textAlign: "center", background: "linear-gradient(135deg, #111827, #1a0e2e)", borderColor: colors.purple }}>
            <div style={{ fontSize: 48, marginBottom: 12 }}>🎓</div>
            <h2 style={{ fontSize: 22, margin: "0 0 10px", color: colors.text }}>Test Your Physics Knowledge</h2>
            <p style={{ color: colors.muted, lineHeight: 1.7, margin: "0 0 20px" }}>
              {total} questions across {topics.length} topics — with full answers and detailed explanations.
              New visitors get <strong style={{ color: colors.gold }}>5 free questions</strong>. Unlock all {total} with a one-time payment.
            </p>
            <div style={{ display: "flex", gap: 12, justifyContent: "center", flexWrap: "wrap" }}>
              <button style={{ ...s.btn, ...s.btnPrimary }} onClick={startFreeQuiz}>▶ Start Free (5 Questions)</button>
              {isPremium && <button style={{ ...s.btn, ...s.btnGold }} onClick={startFullQuiz}>⭐ Full Exam ({total} Qs)</button>}
              {!isPremium && <button style={{ ...s.btn, ...s.btnGold }} onClick={handlePayment}>🔓 Unlock All — {PRICE}</button>}
            </div>
          </div>

          <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fit, minmax(190px, 1fr))", gap: 12, marginBottom: 28 }}>
            {topics.map(t => (
              <div key={t} style={{ ...s.card, padding: "16px 18px", borderLeft: `3px solid ${TOPIC_COLORS[t]}`, margin: 0 }}>
                <div style={{ fontSize: 13, fontWeight: 700, color: TOPIC_COLORS[t], marginBottom: 4 }}>{t}</div>
                <div style={{ fontSize: 12, color: colors.muted }}>{ALL_QUESTIONS[t].length} questions</div>
              </div>
            ))}
          </div>

          {isPremium && (
            <div style={{ ...s.card, background: "#0d1f0d", borderColor: colors.success }}>
              <h3 style={{ color: colors.success, marginTop: 0 }}>✅ Premium Access Active — Browse by Topic</h3>
              <div style={{ display: "flex", gap: 8, flexWrap: "wrap", marginBottom: 16 }}>
                {["All", ...topics].map(t => (
                  <button key={t} onClick={() => setFilterTopic(t)} style={{ ...s.btn, padding: "8px 16px", fontSize: 12, ...(filterTopic === t ? s.btnPrimary : s.btnOutline) }}>{t}</button>
                ))}
              </div>
              <div style={{ display: "flex", flexDirection: "column", gap: 14 }}>
                {filteredTopicQuestions.slice(0, 20).map((q, i) => {
                  const shown = fullShow[q.id];
                  const chosen = fullAnswers[q.id];
                  return (
                    <div key={q.id} style={{ background: "#0a120a", borderRadius: 10, padding: "14px 16px", border: `1px solid ${colors.border}` }}>
                      <div style={{ fontSize: 11, color: TOPIC_COLORS[q.topic], marginBottom: 6 }}>{q.topic}</div>
                      <div style={{ fontSize: 14, marginBottom: 10, lineHeight: 1.6 }}>{i + 1}. {q.q}</div>
                      <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 8 }}>
                        {q.options.map((opt, oi) => {
                          let bg = colors.card;
                          if (chosen !== undefined) {
                            if (oi === q.answer) bg = "#1a3a1a";
                            else if (oi === chosen && chosen !== q.answer) bg = "#3a1a1a";
                          }
                          return (
                            <button key={oi} onClick={() => setFullAnswers(p => ({ ...p, [q.id]: oi }))} style={{ background: bg, border: `1px solid ${chosen !== undefined && oi === q.answer ? colors.success : colors.border}`, borderRadius: 8, padding: "8px 10px", fontSize: 12, color: colors.text, cursor: "pointer", textAlign: "left" }}>
                              {String.fromCharCode(65 + oi)}. {opt}
                            </button>
                          );
                        })}
                      </div>
                      {chosen !== undefined && (
                        <div style={{ marginTop: 8 }}>
                          <button onClick={() => setFullShow(p => ({ ...p, [q.id]: !p[q.id] }))} style={{ ...s.btn, ...s.btnOutline, padding: "6px 14px", fontSize: 12 }}>
                            {shown ? "Hide" : "Show"} Explanation
                          </button>
                          {shown && <div style={{ marginTop: 8, fontSize: 13, color: colors.muted, background: "#0a0e14", padding: "10px 12px", borderRadius: 8 }}>💡 {q.explanation}</div>}
                        </div>
                      )}
                    </div>
                  );
                })}
              </div>
            </div>
          )}
        </div>
      </div>
    );
  }

  // ── QUIZ (Free or Full) ──
  if (screen === "quiz" || screen === "fullquiz") {
    const q = questions[current];
    const pct = ((current) / questions.length) * 100;
    const isFull = screen === "fullquiz";
    return (
      <div style={s.app}>
        <div style={s.header}>
          <div style={s.logo}>⚛ Physics Mastery Exam</div>
          <div style={{ fontSize: 13, color: colors.muted }}>
            {isFull ? "🌟 Premium" : "Free Preview"} · Question {current + 1} of {questions.length}
          </div>
        </div>
        <div style={s.container}>
          <div style={s.progress}><div style={{ height: "100%", background: colors.accent, width: pct + "%", transition: "width 0.4s", borderRadius: 3 }} /></div>
          <div style={{ ...s.card }}>
            <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 14 }}>
              <span style={{ ...s.tag, background: TOPIC_COLORS[q.topic] + "22", color: TOPIC_COLORS[q.topic] }}>{q.topic}</span>
              <span style={{ fontSize: 13, color: colors.muted }}>Q {current + 1}/{questions.length}</span>
            </div>
            <div style={{ fontSize: 17, lineHeight: 1.7, marginBottom: 22, fontWeight: 500 }}>{q.q}</div>
            <div style={{ display: "flex", flexDirection: "column", gap: 10 }}>
              {q.options.map((opt, oi) => {
                let border = `1.5px solid ${colors.border}`;
                let bg = colors.card;
                let txtColor = colors.text;
                if (selected !== null) {
                  if (oi === q.answer) { border = `1.5px solid ${colors.success}`; bg = "#0d2e1a"; }
                  else if (oi === selected) { border = `1.5px solid ${colors.error}`; bg = "#2e0d0d"; }
                }
                return (
                  <button key={oi} onClick={() => handleSelect(oi)} style={{ background: bg, border, borderRadius: 10, padding: "13px 16px", fontSize: 15, color: txtColor, cursor: selected === null ? "pointer" : "default", textAlign: "left", transition: "all 0.2s" }}>
                    <span style={{ fontWeight: 700, marginRight: 10, color: colors.gold }}>{String.fromCharCode(65 + oi)}.</span>{opt}
                    {selected !== null && oi === q.answer && <span style={{ float: "right", color: colors.success }}>✓</span>}
                    {selected !== null && oi === selected && selected !== q.answer && <span style={{ float: "right", color: colors.error }}>✗</span>}
                  </button>
                );
              })}
            </div>
            {showExplanation && (
              <div style={{ marginTop: 18, background: "#0a0d18", border: `1px solid ${colors.purple}30`, borderRadius: 10, padding: "14px 16px" }}>
                <div style={{ fontSize: 12, color: colors.purple, marginBottom: 4, fontWeight: 700 }}>💡 EXPLANATION</div>
                <div style={{ fontSize: 14, color: colors.muted, lineHeight: 1.7 }}>{q.explanation}</div>
              </div>
            )}
            {selected !== null && (
              <div style={{ marginTop: 18, textAlign: "right" }}>
                <button style={{ ...s.btn, ...s.btnPrimary }} onClick={handleNext}>
                  {current + 1 < questions.length ? "Next Question →" : "See Results →"}
                </button>
              </div>
            )}
          </div>
        </div>
      </div>
    );
  }

  // ── RESULT ──
  if (screen === "result") {
    const pct = Math.round((score / FREE_LIMIT) * 100);
    const grade = pct >= 80 ? "Excellent" : pct >= 60 ? "Good" : pct >= 40 ? "Fair" : "Needs Improvement";
    const gradeColor = pct >= 80 ? colors.success : pct >= 60 ? colors.accent : pct >= 40 ? colors.gold : colors.error;
    return (
      <div style={s.app}>
        <div style={s.header}>
          <div style={s.logo}>⚛ Physics Mastery Exam</div>
          <div style={{ fontSize: 14, color: colors.muted }}>Free Preview — Results</div>
        </div>
        <div style={s.container}>
          <div style={{ ...s.card, textAlign: "center", borderColor: gradeColor }}>
            <div style={{ fontSize: 56, marginBottom: 8 }}>🏆</div>
            <div style={{ fontSize: 36, fontWeight: 700, color: gradeColor }}>{score}/{FREE_LIMIT}</div>
            <div style={{ fontSize: 20, color: gradeColor, marginBottom: 8 }}>{grade}</div>
            <div style={{ fontSize: 14, color: colors.muted, marginBottom: 24 }}>{pct}% Correct on the free preview</div>
            <div style={{ display: "flex", gap: 12, justifyContent: "center", flexWrap: "wrap" }}>
              <button style={{ ...s.btn, ...s.btnOutline }} onClick={startFreeQuiz}>🔄 Retry Free Quiz</button>
              <button style={{ ...s.btn, ...s.btnGold }} onClick={handlePayment}>🔓 Unlock Full Exam — {PRICE}</button>
            </div>
          </div>
          <div style={{ ...s.card, background: "#0d1225", borderColor: colors.accent }}>
            <h3 style={{ marginTop: 0, color: colors.accent }}>Your Answers</h3>
            {answers.map((a, i) => (
              <div key={i} style={{ borderBottom: `1px solid ${colors.border}`, paddingBottom: 14, marginBottom: 14 }}>
                <div style={{ fontSize: 11, color: TOPIC_COLORS[a.q.topic], marginBottom: 4 }}>{a.q.topic}</div>
                <div style={{ fontSize: 14, marginBottom: 6 }}>{i + 1}. {a.q.q}</div>
                <div style={{ fontSize: 13, color: a.chosen === a.q.answer ? colors.success : colors.error }}>
                  {a.chosen === a.q.answer ? "✓ Correct:" : "✗ Your answer:"} {a.q.options[a.chosen]}
                </div>
                {a.chosen !== a.q.answer && <div style={{ fontSize: 13, color: colors.success }}>✓ Correct: {a.q.options[a.q.answer]}</div>}
                <div style={{ fontSize: 12, color: colors.muted, marginTop: 6 }}>💡 {a.q.explanation}</div>
              </div>
            ))}
          </div>
          <div style={{ ...s.card, background: "linear-gradient(135deg, #1a0e2e, #0e1a0e)", borderColor: colors.gold, textAlign: "center" }}>
            <div style={{ fontSize: 24, marginBottom: 8 }}>🌟 Want More?</div>
            <p style={{ color: colors.muted, lineHeight: 1.7 }}>Unlock <strong style={{ color: colors.gold }}>70 questions</strong> across all 7 topics with detailed explanations. One-time payment via Telebirr.</p>
            <button style={{ ...s.btn, ...s.btnGold, fontSize: 16 }} onClick={handlePayment}>Unlock Full Access — {PRICE}</button>
          </div>
        </div>
      </div>
    );
  }

  // ── PAYMENT ──
  if (screen === "payment") {
    return (
      <div style={s.app}>
        <div style={s.header}>
          <div style={s.logo}>⚛ Physics Mastery Exam</div>
          <div style={{ fontSize: 14, color: colors.gold }}>🔐 Secure Payment — Telebirr</div>
        </div>
        <div style={s.container}>
          <div style={{ ...s.card, background: "linear-gradient(135deg, #0d1a0d, #0a0e1a)", borderColor: colors.gold, textAlign: "center" }}>
            <div style={{ fontSize: 40, marginBottom: 8 }}>📱</div>
            <h2 style={{ color: colors.gold, marginTop: 0 }}>Pay via Telebirr</h2>
            <div style={{ background: "#0a0e14", borderRadius: 12, padding: "20px", margin: "0 auto 20px", maxWidth: 340, border: `1px solid ${colors.border}` }}>
              <div style={{ fontSize: 12, color: colors.muted, marginBottom: 6 }}>Send payment to</div>
              <div style={{ fontSize: 28, fontWeight: 700, color: colors.success, letterSpacing: 3, fontFamily: "monospace" }}>0919 995 409</div>
              <div style={{ fontSize: 12, color: colors.muted, marginTop: 8 }}>Account Name: Physics Mastery Exam</div>
              <div style={{ marginTop: 12, fontSize: 20, color: colors.gold, fontWeight: 700 }}>Amount: {PRICE}</div>
            </div>

            <div style={{ background: "#0a0e14", borderRadius: 12, padding: "18px", marginBottom: 20, border: `1px solid ${colors.border}`, textAlign: "left" }}>
              <div style={{ fontSize: 13, fontWeight: 700, color: colors.text, marginBottom: 12 }}>📋 How to Pay via Telebirr</div>
              {[
                "Open the Telebirr app on your phone",
                "Tap 'Send Money' or 'Pay'",
                `Enter the number: 0919995409`,
                `Enter the amount: ${PRICE} (50 ETB)`,
                `Add reference: ${payRef}`,
                "Confirm and complete the payment",
                "Click 'I've Paid' below to activate access",
              ].map((step, i) => (
                <div key={i} style={{ display: "flex", gap: 10, marginBottom: 8, alignItems: "flex-start" }}>
                  <span style={{ background: colors.accent, color: "#fff", borderRadius: "50%", width: 22, height: 22, display: "flex", alignItems: "center", justifyContent: "center", fontSize: 11, fontWeight: 700, flexShrink: 0 }}>{i + 1}</span>
                  <span style={{ fontSize: 13, color: colors.muted, lineHeight: 1.5 }}>{step}</span>
                </div>
              ))}
            </div>

            <div style={{ background: "#1a120a", borderRadius: 10, padding: "12px 16px", marginBottom: 20, border: `1px solid ${colors.gold}40` }}>
              <div style={{ fontSize: 12, color: colors.muted }}>Your Reference Code</div>
              <div style={{ fontSize: 20, color: colors.gold, fontFamily: "monospace", fontWeight: 700 }}>{payRef}</div>
              <div style={{ fontSize: 11, color: colors.muted }}>Include this when sending payment</div>
            </div>

            <div style={{ display: "flex", gap: 12, justifyContent: "center", flexWrap: "wrap" }}>
              <button style={{ ...s.btn, ...s.btnOutline }} onClick={() => setScreen("result")}>← Back</button>
              <button style={{ ...s.btn, ...s.btnGold }} onClick={confirmPayment}>✅ I've Paid — Activate Access</button>
            </div>
            <div style={{ fontSize: 11, color: colors.muted, marginTop: 16 }}>
              Having trouble? Contact us via Telebirr number 0919995409
            </div>
          </div>
        </div>
      </div>
    );
  }

  // ── PAYMENT CONFIRMED ──
  if (screen === "payconfirm") {
    const total = Object.values(ALL_QUESTIONS).reduce((a, b) => a + b.length, 0);
    return (
      <div style={s.app}>
        <div style={s.header}>
          <div style={s.logo}>⚛ Physics Mastery Exam</div>
          <div style={{ fontSize: 14, color: colors.success }}>✅ Premium Access Activated</div>
        </div>
        <div style={s.container}>
          <div style={{ ...s.card, textAlign: "center", borderColor: colors.success, background: "linear-gradient(135deg, #0d2e1a, #0a0e1a)" }}>
            <div style={{ fontSize: 60, marginBottom: 12 }}>🎉</div>
            <h2 style={{ color: colors.success, marginTop: 0 }}>Payment Confirmed!</h2>
            <p style={{ color: colors.muted, lineHeight: 1.7 }}>
              You now have <strong style={{ color: colors.gold }}>full access</strong> to all <strong style={{ color: colors.gold }}>{total} questions</strong> across 7 physics topics.
            </p>
            <div style={{ display: "flex", gap: 12, justifyContent: "center", flexWrap: "wrap" }}>
              <button style={{ ...s.btn, ...s.btnGold }} onClick={startFullQuiz}>🚀 Start Full Exam ({total} Qs)</button>
              <button style={{ ...s.btn, ...s.btnOutline }} onClick={() => setScreen("home")}>Browse Topics</button>
            </div>
          </div>
        </div>
      </div>
    );
  }

  return null;
}
