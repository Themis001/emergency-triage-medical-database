# Emergency Triage -- Medical Conditions Database

## Cardiac and Neurological

  -----------------------------------------------------------------------------------------------------------
  ID         Medical        Department    Doctor           Green --       Yellow -- Needs   Red -- Critical
             condition                    specialization   Stable / no    assessment        warning signs
                                                           identified red                   
                                                           flags                            
  ---------- -------------- ------------- ---------------- -------------- ----------------- -----------------
  MED001     Heart attack   Cardiology    Cardiologist     No current     New chest         Persistent chest
                                                           symptoms       discomfort on     pressure,
                                                           (risk-factor   exertion          sweating,
                                                           screening                        breathlessness,
                                                           only)                            pain radiating to
                                                                                            arm or jaw,
                                                                                            fainting

  MED002     Angina         Cardiology    Cardiologist     No current     Predictable chest Chest pain at
                                                           chest pain     tightness during  rest, prolonged
                                                                          exertion,         or worsening pain
                                                                          relieved by rest  

  MED003     Acute heart    Cardiology    Cardiologist     Stable, mild   Increasing        Severe
             failure (fluid                                leg swelling   breathlessness,   breathlessness at
             in lungs)                                                    swollen legs,     rest, pink frothy
                                                                          difficulty lying  sputum, confusion
                                                                          flat              

  MED004     Atrial         Cardiology    Cardiologist     Known          Palpitations,     Chest pain,
             fibrillation                                  irregular      mild dizziness,   fainting, severe
             (irregular                                    rhythm, no     breathlessness    breathlessness,
             heartbeat)                                    symptoms                         stroke symptoms

  MED005     Hypertensive   Cardiology /  Cardiologist /   Elevated blood Very high blood   Very high blood
             crisis         Emergency     Emergency        pressure       pressure          pressure with
                            Medicine      Physician        without        requiring prompt  chest pain,
                                                           symptoms or    reassessment      neurological
                                                           signs of acute                   symptoms,
                                                           organ injury                     confusion or
                                                                                            breathlessness

  MED006     Stroke         Neurology     Neurologist /    No new         New transient     Sudden facial
                                          Emergency        neurological   weakness or       droop, arm
                                          Physician        symptoms       speech            weakness, speech
                                                                          disturbance       difficulty,
                                                                                            vision loss or
                                                                                            loss of balance

  MED007     Brain          Neurology /   Neurologist /    Not applicable Not applicable    Sudden severe
             haemorrhage    Emergency     Neurosurgeon     once suspected once suspected    headache,
                            Medicine                                                        vomiting,
                                                                                            confusion,
                                                                                            seizure or
                                                                                            collapse

  MED008     Pulmonary      Pulmonology / Pulmonologist /  No symptoms    Mild unexplained  Sudden severe
             embolism (lung Emergency     Emergency        (risk-factor   breathlessness or breathlessness,
             clot)          Medicine      Physician        screening      chest discomfort  chest pain,
                                                           only)                            fainting or
                                                                                            coughing blood

  MED009     Seizures /     Neurology /   Neurologist /    Known          Single seizure    Seizure lasting 5
             Status         Emergency     Emergency        epilepsy,      followed by full  minutes or
             epilepticus    Medicine      Physician        fully          recovery          longer, or
                                                           recovered and                    repeated seizures
                                                           stable                           without recovery

  MED010     Severe         Neurology     Neurologist      Mild familiar  Severe familiar   Sudden
             migraine                                      headache, no   headache with     thunderclap
                                                           warning signs  nausea or light   headache, new
                                                                          sensitivity       neurological
                                                                                            deficit or
                                                                                            confusion
  -----------------------------------------------------------------------------------------------------------

## Respiratory and Infectious Diseases

  --------------------------------------------------------------------------------------------------------
  ID         Medical      Department    Doctor           Green --       Yellow -- Needs  Red -- Critical
             condition                  specialization   Stable / no    assessment       warning signs
                                                         identified red                  
                                                         flags                           
  ---------- ------------ ------------- ---------------- -------------- ---------------- -----------------
  MED011     Severe       Pulmonology / Pulmonologist /  No current     Wheezing or      Severe
             asthma       Emergency     Emergency        symptoms       cough requiring  breathlessness,
             attack       Medicine      Physician                       assessment       inability to
                                                                                         speak,
                                                                                         exhaustion, blue
                                                                                         lips or very poor
                                                                                         air movement

  MED012     Moderate     Pulmonology   Pulmonologist    No current     Wheezing, chest  Severe
             asthma                                      symptoms       tightness, mild  breathlessness,
             attack                                                     to moderate      inability to
                                                                        breathlessness   speak or poor
                                                                                         response to
                                                                                         prescribed
                                                                                         reliever

  MED013     Pneumonia    Pulmonology / Pulmonologist /  Mild cough,    Fever,           Severe breathing
                          General       Physician        normal         productive       difficulty, blue
                          Medicine                       breathing      cough, chest     lips, confusion
                                                                        discomfort       or low oxygen

  MED014     Common cold  General       General          Runny nose,    Fever, body      Severe
             / flu        Medicine      Physician        sneezing, mild aches, worsening breathlessness,
                                                         cough          cough            confusion or
                                                                                         chest pain

  MED015     Sepsis /     Emergency     Emergency        No symptoms    Suspected        Confusion, very
             Septic shock Medicine /    Physician /      (risk-factor   infection with   low blood
                          General       Intensivist      screening      fever and        pressure, cold
                          Medicine                       only)          worsening        clammy skin,
                                                                        condition        rapid breathing
                                                                                         or collapse

  MED016     Meningitis   General       Physician /      Not applicable Fever with       Fever, stiff
                          Medicine /    Neurologist      once suspected headache or neck neck, severe
                          Neurology                                     discomfort       headache,
                                                                                         confusion,
                                                                                         seizure or
                                                                                         reduced
                                                                                         consciousness

  MED017     Dengue fever General       General          Mild fever,    High fever,      Severe abdominal
                          Medicine      Physician        body aches,    headache, rash,  pain, persistent
                                                         normal fluid   body pain        vomiting,
                                                         intake                          bleeding, cold
                                                                                         clammy skin or
                                                                                         shock signs

  MED018     Severe       Emergency     Emergency        Not applicable Warning signs    Shock,
             dengue       Medicine /    Physician /      once severe    requiring        significant
                          General       Physician        dengue is      hospital         bleeding or
                          Medicine                       suspected      assessment       severe organ
                                                                                         dysfunction

  MED019     Malaria      General       General          No symptoms    Fever, chills,   Confusion,
                          Medicine      Physician /      (risk-factor   sweating,        seizures,
                                        Infectious       screening      headache         breathing
                                        Disease          only)                           difficulty or
                                        Specialist                                       collapse

  MED020     Typhoid      General       General          No symptoms    Persistent       Severe abdominal
                          Medicine      Physician /      (risk-factor   fever, weakness, pain, intestinal
                                        Infectious       screening      abdominal        bleeding,
                                        Disease          only)          discomfort       confusion or
                                        Specialist                                       shock
  --------------------------------------------------------------------------------------------------------

## Gastrointestinal and Abdominal Conditions

  ----------------------------------------------------------------------------------------------------------------
  ID         Medical condition Department         Doctor               Green --       Yellow --    Red -- Critical
                                                  specialization       Stable / no    Needs        warning signs
                                                                       identified red assessment   
                                                                       flags                       
  ---------- ----------------- ------------------ -------------------- -------------- ------------ ---------------
  MED021     Appendicitis      General Surgery    General Surgeon      Mild abdominal Increasing   Severe
                                                                       discomfort     abdominal    abdominal pain,
                                                                       without        pain,        rigid abdomen,
                                                                       progression    especially   fever or
                                                                                      lower right  collapse
                                                                                      side         

  MED022     Ruptured appendix General Surgery /  General Surgeon /    Not applicable Not          Severe
             / Peritonitis     Emergency Medicine Emergency Physician  once suspected applicable   widespread
                                                                                      once         abdominal pain,
                                                                                      suspected    rigid abdomen,
                                                                                                   fever or shock

  MED023     Kidney stones     Urology            Urologist            Mild           Severe flank Fever with
                                                                       intermittent   pain, blood  flank pain,
                                                                       side pain      in urine,    inability to
                                                                                      nausea or    pass urine,
                                                                                      vomiting     collapse or
                                                                                                   signs of sepsis

  MED024     Gastroenteritis   General Medicine   General Physician    Loose stools,  Repeated     Fainting,
             with dehydration                                          drinking       vomiting,    confusion,
                                                                       fluids         dry mouth,   severe weakness
                                                                       normally       reduced      or shock signs
                                                                                      urination or 
                                                                                      dizziness    

  MED025     Mild diarrhoea    General Medicine   General Physician    Occasional     Frequent     Bloody stools,
                                                                       loose stools,  stools or    severe
                                                                       normal         mild cramps  dehydration or
                                                                       hydration                   fainting

  MED026     Acidity / Mild    General Medicine / General Physician /  Occasional     Persistent   Vomiting blood,
             gastritis         Gastroenterology   Gastroenterologist   heartburn,     burning      black stools,
                                                                       mild           pain, nausea severe chest or
                                                                       discomfort     or recurrent abdominal pain
                                                                                      vomiting     

  MED027     Vomiting blood    Gastroenterology / Gastroenterologist / Not applicable Not          Blood or
             (GI bleeding)     Emergency Medicine Emergency Physician  once suspected applicable   coffee-ground
                                                                                      once         material in
                                                                                      suspected    vomit, fainting
                                                                                                   or shock signs

  MED028     Internal organ    Emergency Medicine Emergency Physician  Not applicable Not          Severe
             bleeding          / General Surgery  / General Surgeon    once suspected applicable   abdominal pain,
                                                                                      once         pale skin,
                                                                                      suspected    rapid pulse,
                                                                                                   dizziness or
                                                                                                   collapse

  MED029     Urinary infection General Medicine / General Physician /  Mild burning   Fever,       Fever with
             with high fever   Urology            Urologist            urination      frequent     confusion, low
                                                                       without fever  urination,   blood pressure,
                                                                                      lower        severe flank
                                                                                      abdominal    pain or shock
                                                                                      discomfort   signs

  MED030     Severe food       General Medicine / General Physician /  Mild nausea or Repeated     Bloody vomit or
             poisoning         Emergency Medicine Emergency Physician  stomach cramps vomiting or  stools, severe
                                                                                      diarrhoea    dehydration,
                                                                                                   confusion or
                                                                                                   collapse
  ----------------------------------------------------------------------------------------------------------------

## Metabolic, Trauma and General Conditions

  -------------------------------------------------------------------------------------------------------------
  ID         Medical          Department      Doctor            Green --      Yellow --      Red -- Critical
             condition                        specialization    Stable / no   Needs          warning signs
                                                                identified    assessment     
                                                                red flags                    
  ---------- ---------------- --------------- ----------------- ------------- -------------- ------------------
  MED031     Diabetic         Endocrinology / Endocrinologist / Not           High blood     Deep rapid
             ketoacidosis     Emergency       Emergency         applicable    sugar with     breathing,
                              Medicine        Physician         once          nausea,        repeated vomiting,
                                                                suspected     abdominal      confusion or
                                                                              discomfort or  unconsciousness
                                                                              ketones        

  MED032     Uncontrolled     Endocrinology / Endocrinologist / High blood    Excessive      Confusion, severe
             diabetes         General         General Physician sugar without thirst,        dehydration,
                              Medicine                          acute         frequent       vomiting or
                                                                symptoms      urination,     abnormal breathing
                                                                              fatigue or     
                                                                              blurred vision 

  MED033     Eclampsia        Obstetrics /    Obstetrician /    Pregnancy     High blood     Seizures during
                              Emergency       Emergency         without       pressure,      pregnancy or
                              Medicine        Physician         warning       severe         postpartum
                                                                symptoms      headache or    
                                                                              visual         
                                                                              disturbances   
                                                                              during         
                                                                              pregnancy or   
                                                                              postpartum     

  MED034     Anaphylaxis      Emergency       Emergency         Mild          Widespread     Throat or tongue
                              Medicine        Physician /       localized     hives or       swelling,
                                              Allergist         skin rash     swelling       breathing
                                                                without other without        difficulty or
                                                                symptoms      breathing or   collapse
                                                                              circulation    
                                                                              symptoms       

  MED035     Severe           General         General Physician Normal        Dry mouth,     Confusion,
             dehydration      Medicine /      / Emergency       hydration, no thirst,        collapse, very low
                              Emergency       Physician         symptoms      reduced        blood pressure or
                              Medicine                                        urination or   shock signs
                                                                              dizziness      

  MED036     Bone fracture    Orthopaedics /  Orthopaedic       Minor pain    Localized      Open fracture,
                              Emergency       Surgeon /         without       pain,          uncontrolled
                              Medicine        Emergency         deformity or  swelling,      bleeding or absent
                                              Physician         loss of       bruising or    circulation to
                                                                function      difficulty     limb
                                                                              moving         

  MED037     Severe head      Emergency       Emergency         Minor bump,   Persistent     Unconsciousness,
             injury           Medicine /      Physician /       fully alert,  headache,      seizure,
                              Neurosurgery    Neurosurgeon      no warning    dizziness or   confusion, unequal
                                                                signs         vomiting       pupils or
                                                                                             deterioration

  MED038     Heat stroke      Emergency       Emergency         Mild heat     Heat exposure  High body
                              Medicine        Physician         discomfort,   with weakness, temperature with
                                                                normal mental dizziness or   confusion, seizure
                                                                state         heavy sweating or collapse

  MED039     Seasonal allergy General         General Physician Mild sneezing Persistent     Breathing
             / Skin allergy   Medicine /      / Dermatologist   or localized  rash,          difficulty, throat
                              Dermatology                       itching       widespread     swelling or
                                                                              itching or     collapse
                                                                              swelling       

  MED040     Conjunctivitis   Ophthalmology   Ophthalmologist   Mild redness, Persistent     Severe eye pain,
                                                                watery eyes   redness,       sudden vision
                                                                              discharge or   loss, or chemical
                                                                              discomfort     / penetrating eye
                                                                                             injury
  -------------------------------------------------------------------------------------------------------------

------------------------------------------------------------------------

## Department Reference

  -----------------------------------------------------------------------
  Medical department                  Conditions covered
  ----------------------------------- -----------------------------------
  Cardiology                          Heart attack, angina, acute heart
                                      failure, atrial fibrillation,
                                      hypertensive crisis

  Neurology                           Stroke, brain haemorrhage,
                                      seizures, severe migraine

  Pulmonology                         Asthma attacks, pneumonia,
                                      pulmonary embolism

  General Medicine                    Common cold / flu, sepsis,
                                      meningitis, dengue, malaria,
                                      typhoid, gastroenteritis,
                                      diarrhoea, gastritis, urinary
                                      infection, food poisoning,
                                      diabetes, dehydration, allergies

  General Surgery                     Appendicitis, ruptured appendix /
                                      peritonitis, internal bleeding

  Gastroenterology                    GI bleeding, gastritis,
                                      gastrointestinal conditions

  Urology                             Kidney stones, urinary infections

  Endocrinology                       Diabetic ketoacidosis, uncontrolled
                                      diabetes

  Obstetrics                          Eclampsia

  Orthopaedics                        Bone fractures

  Neurosurgery                        Brain haemorrhage, severe head
                                      injury

  Dermatology                         Skin allergy

  Ophthalmology                       Conjunctivitis

  Emergency Medicine                  Critical or unstable presentations
                                      across all conditions
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## Notes on Classification

-   Green means no listed warning signs have been identified from the
    information entered; it does not rule out serious illness.
-   Yellow indicates the need for prompt clinical assessment.
-   Red indicates warning signs that require immediate escalation to
    emergency medical staff.
-   "Not applicable once suspected" means the condition should not be
    assigned a routine pathway after it is suspected.
-   The symptom examples are preliminary reference data, not a validated
    clinical decision rule. Final triage decisions must follow an
    approved clinical protocol and be confirmed by qualified healthcare
    professionals.
