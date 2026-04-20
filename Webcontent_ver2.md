# **The Architecture of Illusion: A Comprehensive Educational Guide to Deepfakes and Voice Cloning**

## **Web Page 1: The New Reality—Understanding Synthetic Media**

The human brain is an evolutionary marvel, finely tuned over millennia to recognize patterns, interpret facial micro-expressions, and respond to the familiar acoustic cadence of a loved one's voice. For generations, the foundational heuristic of human trust has been incredibly simple: seeing is believing, and hearing is knowing. Today, that heuristic has been mathematically dismantled. We have crossed a threshold into an era of synthetic reality, where artificial intelligence can perfectly replicate the acoustic fingerprint of a human voice and the physical idiosyncrasies of a human face.1

This educational module is designed to explore the mechanics, benefits, threats, and legal landscapes of synthetic media. Commonly referred to as "deepfakes" and "voice cloning," this technology is neither inherently malicious nor universally benevolent. It is a highly sophisticated mirror of human intent. It is a technology capable of restoring the voices of actors silenced by cancer, yet it is equally capable of weaponizing our deepest psychological vulnerabilities to orchestrate multimillion-dollar corporate heists.3 To navigate this new landscape, we must first understand how the illusion is constructed.

### **The Evolution of Digital Forgery**

The concept of altering digital media is not new, but the methodology has undergone a radical transformation. In the 1990s and early 2000s, creating realistic synthetic media required teams of highly skilled computer-generated imagery (CGI) artists, massive studio budgets, and months of painstaking, pixel-by-pixel rendering.1

The technical turning point occurred in 2014 with the invention of the Generative Adversarial Network (GAN) by researcher Ian Goodfellow.1 This breakthrough shifted the burden of creation from human artists to self-teaching machine learning algorithms.8 However, the technology remained largely confined to academic and corporate research laboratories until late 2017\.

In a watershed moment for digital media, an anonymous Reddit user operating under the pseudonym "deepfakes" released a series of pornographic videos where the faces of famous actresses had been algorithmically grafted onto the bodies of adult film performers.1 More impactfully, the user released the open-source code used to create the forgeries. This act fundamentally democratized the technology.1

The barrier to entry plummeted practically overnight. Open-source software like DeepFaceLab allowed everyday internet users with consumer-grade graphics cards to experiment with synthetic media.1 The volume of deepfakes online exploded. Cybersecurity analysts tracked an increase from roughly 500,000 synthetic media files in 2023 to an estimated 8 million by 2025, representing an annual growth rate approaching 900 percent.10 Today, sophisticated cloud-based platforms allow individuals with zero background in machine learning or coding to execute complex video and audio forgeries in a matter of minutes.12

### **The Mechanics of Deception: How GANs and Autoencoders Work**

To understand why deepfakes are so convincing, one must look at the underlying architecture of the neural networks that create them. The most prominent engine behind synthetic imagery is the Generative Adversarial Network (GAN).13

A GAN operates through a continuous, zero-sum competition between two distinct neural networks. The first network is the "Generator." Its job is to study a massive dataset of human faces and attempt to create a completely new, synthetic image that looks authentic.7 The second network is the "Discriminator." Acting as a digital detective, the Discriminator evaluates the Generator's output against the real dataset, searching for lighting errors, structural anomalies, or pixel distortions.7

Educators often use the analogy of a culinary student and a master food critic. The student (the Generator) attempts to cook a dish that tastes exactly like it came from a Michelin-starred restaurant. The critic (the Discriminator) tastes the dish, identifies the flaws, and rejects it.15 With every rejection, the student learns exactly what went wrong, adjusts the recipe, and tries again. This adversarial loop repeats millions of times at lightning speed. Eventually, the Generator becomes so proficient at replicating the subtle textures of human skin, the reflections in the cornea, and the micro-movements of a jawline that the Discriminator can no longer distinguish the fake from the genuine article.16

While GANs excel at generating entirely new faces, the classic "face swap" video relies heavily on a different architecture known as an autoencoder.18 An autoencoder is a neural network designed to compress data into a simplified mathematical representation and then reconstruct it.19 To create a face swap, the system studies thousands of images of two different people. It uses a single, shared encoder to learn the universal geometry of a human face—where the eyes are positioned, how the mouth moves during speech, and how shadows interact with cheekbones. However, it uses two entirely distinct decoders, one trained exclusively to draw the first person, and one trained exclusively to draw the second person.19

The deepfake illusion is achieved by feeding footage of the first person into the shared encoder to capture their dynamic expressions, but then forcing that compressed data through the decoder assigned to the second person. The result is a seamless video where the second person perfectly mimics the exact facial expressions and head movements of the original subject.19

### **The Anatomy of a Voice Clone**

Voice cloning, a critical subset of deepfake technology, focuses on synthesizing the unique acoustic properties of an individual's speech.12 The human voice is an incredibly complex instrument, defined by pitch, timbre, breath patterns, and emotional inflection. Modern neural voice cloning captures these nuances through a sophisticated, multi-stage pipeline.22

The process begins by feeding the system a sample of the target's voice. While older systems required hours of pristine studio recordings, advanced models released by 2025 require as little as three seconds of clean audio extracted from a public social media post or a voicemail.11 This raw audio is mathematically transformed into a mel-spectrogram, which is a visual representation of the sound's frequency spectrum over time.12

A deep learning model analyzes these spectrograms to extract a "speaker embedding"—a unique mathematical fingerprint of the person's vocal identity.26 Once this identity is isolated, the artificial intelligence does something remarkable: it disentangles the identity of the speaker from the actual words they are saying.12 This separation allows the model to hold the "who" constant while changing the "what." Using advanced text-to-speech engines and vocoders like WaveNet or HiFi-GAN, a user can type any script into the interface, and the system will output a highly realistic audio file that sounds exactly like the target individual, complete with their natural pauses, breaths, and regional accents.12

| Technical Architecture | Primary Mechanism | Common Application | Output Characteristics |
| :---- | :---- | :---- | :---- |
| **Generative Adversarial Network (GAN)** | Two competing networks (Generator and Discriminator) loop until the forgery is flawless. | Generating entirely new synthetic faces, full-body motion, or realistic art. | Extremely high realism; capable of creating non-existent digital personas that fool the human eye.13 |
| **Autoencoder** | Compresses facial movements into a base vector, then decodes them using a target person's facial dataset. | Face-swapping in existing video footage or photographs. | High fidelity; heavily used in Hollywood de-aging and unauthorized image manipulation.18 |
| **Neural Voice Cloning** | Extracts speaker embeddings from mel-spectrograms to separate vocal identity from linguistic content. | Audio deepfakes, live voice conversion, text-to-speech synthesis. | Indistinguishable from reality; requires less than 5 seconds of source audio to execute a perfect clone.12 |

## ---

**Web Page 2: The Light in the Shadows—Innovations and Benefits**

The cultural narrative surrounding synthetic media is overwhelmingly dominated by its potential for harm, fraud, and deception. However, this perspective ignores a fundamental truth about technology: a tool capable of flawlessly replicating reality possesses an extraordinary power to restore, preserve, and educate. When guided by ethical frameworks and clear consent, deepfakes and voice cloning are revolutionizing the global entertainment industry, providing unprecedented accessibility to individuals with severe medical disabilities, and creating highly immersive new paradigms for historical research and education.1

### **Industry Innovation: Hollywood's Digital Fountain of Youth**

The film and television industry has enthusiastically adopted synthetic media to solve complex narrative and logistical challenges that were previously considered impossible or prohibitively expensive.29 For decades, altering an actor's age required massive budgets, unpredictable traditional CGI, and extensive makeup, often resulting in an unnatural, waxy appearance that distracted audiences.31 Deepfake technology has bridged this gap with astonishing realism.

A premier example of this shift occurred during the production of the Disney+ series *The Mandalorian*. In the season two finale, showrunner Jon Favreau faced a monumental creative challenge: the script required a dramatic appearance by a twenty-something Luke Skywalker, but actor Mark Hamill was nearly seventy years old.33 The visual effects team utilized a combination of a physical body double to perform the action sequences and a deepfake facial overlay to recreate Hamill's youthful appearance.34

More remarkably, the character's voice was completely synthetic.34 Partnering with the Ukrainian artificial intelligence audio company Respeecher, Lucasfilm fed decades-old archival audio of Mark Hamill—gathered from old radio broadcasts, automated dialogue replacement (ADR) sessions, and early 1980s interviews—into a neural network.33 The machine learned the exact timbre, pitch, and cadence of Hamill's voice from that specific era. The resulting dialogue was entirely generated by AI without Hamill speaking a single new word, yet it was so flawlessly executed that audiences and industry insiders alike failed to realize it was a synthetic clone for nearly nine months after the episode aired.33

The democratization of this technology also altered the traditional Hollywood hierarchy. Shortly after the episode's broadcast, an amateur visual effects artist operating under the YouTube pseudonym "Shamook" posted a video demonstrating how open-source deepfake software could significantly improve upon the multi-million-dollar visual effects used by the studio.32 Shamook's deepfake smoothed out the digital textures, corrected the lighting in the character's eyes, and provided a vastly superior, photorealistic result. Rather than issuing a copyright strike or ignoring the critique, Lucasfilm publicly acknowledged the superiority of the AI-driven approach and hired Shamook as their Senior Facial Capture Artist, signaling a permanent shift in how major studios approach visual effects.32

### **Life and Accessibility: Reclaiming Stolen Voices**

Perhaps the most profound and emotionally resonant application of voice cloning lies in the medical field, specifically for patients suffering from conditions that rob them of their ability to speak, such as throat cancer, strokes, or Amyotrophic Lateral Sclerosis (ALS).23

For decades, patients who lost their vocal capabilities were forced to communicate using generic, robotic text-to-speech devices. While functional, these devices strip the user of their vocal identity, replacing the warmth of human expression with an emotionless machine drone.39 Voice cloning has revolutionized this experience. Today, patients recently diagnosed with ALS engage in a proactive process known as "voice banking." While their voice is still strong, they record a series of specific sentences into an AI software platform.3

The neural network uses these recordings to map the acoustic boundaries and emotional range of the patient's voice.3 Once the disease inevitably claims their natural speech, the patient can use an eye-tracking camera or a keyboard to type their thoughts. The communication device then speaks those words aloud in the patient's exact, original voice—complete with their native regional accent, emotional inflections, and personal quirks.3 For a grandparent suffering from ALS, the ability to continue reading bedtime stories to a grandchild in their own recognizable, loving voice represents an incalculable reclamation of human dignity and identity.42

This life-changing technology reached the global stage through the story of Hollywood actor Val Kilmer. In 2014, Kilmer underwent a tracheotomy to treat aggressive throat cancer. The procedure saved his life but permanently and severely degraded his vocal cords, reducing his iconic voice to a strained, difficult-to-understand rasp.5 When producers sought to bring Kilmer back to reprise his role as "Iceman" for the 2022 blockbuster *Top Gun: Maverick*, they partnered with the London-based AI startup Sonantic.45

The project faced severe technical hurdles. Typically, AI voice models require hours of crisp, studio-quality recordings to build a viable clone. Sonantic only had access to archival movie dialogue from Kilmer's past films, which was heavily polluted with background noise, sound effects, and music.44 After meticulously scrubbing the audio, the engineers were left with roughly one-tenth of the data normally required for a voice model.44 Undeterred, Sonantic developed custom algorithms specifically designed to extrapolate vocal patterns from scarce, low-quality data. They generated over forty distinct voice models for Kilmer, eventually selecting the most expressive one.44 The final model not only allowed Kilmer to seamlessly deliver an emotional line of dialogue in the film, but it also provided him with a personalized desktop application to communicate in his daily life, utilizing a voice that is undeniably, authentically his own.44

### **Research and Education: Experiencing Alternate Histories**

In the academic and educational sectors, deepfakes are being leveraged to create highly immersive historical simulations, transforming the way students and researchers interact with the past.48 The most prominent and critically acclaimed example of this is the "In Event of Moon Disaster" project, developed by the MIT Center for Advanced Virtuality.50

When the Apollo 11 astronauts attempted the first lunar landing in July 1969, the outcome was highly uncertain, and the risk of catastrophic failure was very real. Recognizing this, presidential speechwriter William Safire drafted a somber contingency speech for President Richard Nixon to deliver to the nation in the event that Neil Armstrong and Buzz Aldrin were stranded and left to die on the moon.52 Because the mission succeeded, this tragic eulogy was quietly filed away in the National Archives and never read aloud.

Fifty years later, MIT researchers used advanced deep learning, voice cloning, and video dialogue replacement techniques to construct a flawless alternative history.50 They hired an actor to read the contingency speech, utilized the synthetic audio company Respeecher to clone Nixon's exact vocal timbre from the era, and employed Canny AI to map the lip movements perfectly onto archival television footage of the President.50 The result is a haunting, hyper-realistic television broadcast of Nixon informing a horrified world of a tragedy that never actually occurred.

Crucially, the purpose of the MIT project was not to deceive the public, but to vaccinate them against deception. Exhibited as an interactive art installation at film festivals and integrated into educational curricula, the project serves as a visceral, undeniable demonstration of the power of synthetic media.53 By exposing audiences to a flawless forgery of a known historical truth, the researchers aim to foster critical awareness and media literacy. The project visually proves that the public must transition from passive consumption of media to active, critical verification in the digital age.50

## ---

**Web Page 3: The Dark Economy—Fraud and Exploitation**

Where technologists and medical professionals see a tool for creativity and restoration, cybercriminals and bad actors see an unprecedented mechanism for exploitation. The underlying danger of synthetic media is that it effortlessly bypasses traditional cybersecurity perimeters—such as firewalls and complex passwords—by targeting the ultimate vulnerability in any system: the human element.55

In recent years, the malicious deployment of deepfake video and AI voice cloning has fueled a catastrophic rise in massive corporate heists and emotionally devastating consumer extortion schemes.2 The following real-world examples illustrate the terrifying efficacy of these attacks.

### **Example 1: The $25 Million Illusion (Corporate Fraud)**

In January 2024, the multinational engineering firm Arup fell victim to one of the most sophisticated and lucrative cyber-heists in corporate history.2 The attack did not rely on brute-forcing passwords or injecting malware; it relied entirely on deepfake technology and psychological manipulation.

An employee working in the firm's Hong Kong finance department received an email, purportedly from Arup's Chief Financial Officer (CFO), requesting the urgent execution of several highly confidential corporate wire transfers.2 Trained in basic cybersecurity protocols and aware of standard email phishing tactics, the employee correctly identified the email as suspicious and hesitated to comply.2

To alleviate these concerns and establish authority, the perpetrators immediately organized a live video conference call. When the finance employee logged into the meeting, his suspicions completely vanished. Looking back at him from the screen were the familiar, high-resolution faces of the CFO and several other senior colleagues from the company.2 They spoke with their usual cadences, engaged in the flow of the meeting, and explicitly authorized the transactions in real-time.2

Convinced by the visual and auditory evidence that the request was entirely legitimate, the employee proceeded to execute fifteen separate wire transfers to five different bank accounts, totaling 200 million Hong Kong dollars (approximately $25.6 million USD).2 It was only a week later, when the employee casually mentioned the successful transfers in a conversation with the corporate headquarters, that the devastating truth emerged.58

Every single participant on that video call, with the exception of the victim, was an AI-generated deepfake.2

The attackers had spent months meticulously scraping publicly available footage of the Arup executives from YouTube interviews, recorded virtual company meetings, and public appearances.2 They utilized these datasets to train deep learning models, allowing them to puppet the digital avatars and clone their voices flawlessly. Arup's Chief Information Officer, Rob Greig, later noted the terrifying reality of the incident: it was not a hack in the traditional sense. No digital infrastructure was breached, and no corporate data was compromised.60 It was an act of "technology-enhanced social engineering" that weaponized the fundamental human reliance on visual trust.60

### **Example 2: Weaponizing the Limbic System (Virtual Kidnapping)**

While corporate deepfake attacks target robust financial infrastructure and executives, consumer-level voice cloning attacks are designed to be far more intimate. They aim to bypass logic entirely by hijacking the victim's limbic system—the emotional center of the human brain responsible for the fight-or-flight response.61

The traditional "grandparent scam," in which a criminal calls an elderly victim pretending to be a relative trapped in jail or stranded overseas, has been supercharged by artificial intelligence.62 Today, scammers scour social media platforms like TikTok, Instagram, and Facebook for any brief audio clip of a target.64 Just three seconds of audio is sufficient to train a neural network to clone a person's voice perfectly.4

This technology has given rise to a horrific new trend: virtual kidnapping. In 2023, Jennifer DeStefano, a mother residing in Arizona, answered her phone while running errands. On the other end of the line was the unmistakable voice of her 15-year-old daughter, Briana, sobbing in absolute terror, screaming, "Mom, I messed up".4 A man's aggressive voice then interrupted the call, demanding a $1 million ransom and explicitly threatening to harm or kill the teenager if the mother dared to contact the police.4

The voice on the phone was not a generic, pre-recorded plea; it possessed Briana's exact pitch, her specific crying patterns, and her unique emotional inflections.4 Panic immediately overrode DeStefano's critical thinking. It was only through the sheer luck of bystanders intervening and managing to contact her husband—who confirmed that Briana was perfectly safe on a school ski trip—that the digital illusion was finally broken.4

These scams are devastatingly effective because they execute a flawless, two-pronged psychological attack: they spoof the caller ID to make the incoming call appear legitimate on the victim's phone screen, and they use the cloned voice to trigger sheer, blinding terror.66 As cybersecurity experts note, when humans are terrified, cognitive reasoning collapses. By the time the victim's logic recovers from the shock, the money has already been wired or transferred via cryptocurrency, rendering it untraceable and unrecoverable.61

| Fraud Typology | Primary Target | AI Mechanism Used | Psychological Trigger |
| :---- | :---- | :---- | :---- |
| **Executive Impersonation (Corporate)** | Finance employees, corporate leaders.2 | Real-time video deepfakes, cloned voice commands.2 | Deference to authority, professional urgency, visual confirmation.60 |
| **Virtual Kidnapping (Consumer)** | Parents, family members.66 | High-fidelity voice cloning using social media audio.64 | Extreme fear, protective instincts, limbic system hijack.4 |
| **The Grandparent Scam (Consumer)** | Elderly individuals.62 | Voice cloning simulating distress, accidents, or arrests.63 | Empathy, familial duty, confusion.62 |

## ---

**Web Page 4: Shattering the Illusions—Debunking Misconceptions**

The rapid proliferation and increasing sophistication of synthetic media have generated a cloud of public anxiety. Much of this anxiety, however, is rooted in fundamental misunderstandings about the technology's capabilities, who it targets, and its current legal standing.68 To build societal resilience against AI-driven fraud, it is absolutely necessary to shatter these illusions and replace outdated assumptions with concrete facts.

### **Myth 1: "I can spot a deepfake with my naked eye."**

The most dangerous misconception regarding synthetic media is human overconfidence. There is a widespread, persistent belief that a keen observer can simply look for blurred edges around a face, missing shadows, robotic speech patterns, or a lack of natural blinking to spot a digital forgery.69

**The Reality:** While this was true in 2018, it is a fatal assumption today. Machine learning models iterate and improve at a pace that far exceeds human perceptual evolution. The algorithms have long since corrected for blinking anomalies, waxy skin textures, and mismatched lighting.8 In controlled, peer-reviewed studies published on platforms like arXiv, human participants routinely and repeatedly failed to distinguish real footage from deepfakes, often defaulting to a "seeing-is-believing" heuristic that leaves them highly vulnerable.70

In the ongoing arms race between AI generation and deepfake detection, generation almost always holds the high ground. Human instinct is simply no longer a viable security protocol. The perceptual tells that once gave away synthetic voices and videos have largely disappeared, meaning that individuals and corporations must rely on algorithmic detection tools and strict behavioral verification protocols rather than their own senses.10

### **Myth 2: "Deepfakes only target celebrities and politicians."**

Because the earliest, most highly publicized deepfakes involved high-profile figures like Barack Obama, Tom Cruise, or popular Hollywood actresses, a false sense of security has emerged among the general public. Many believe that ordinary, private citizens are simply not famous enough to be worth the computational effort required to create a deepfake.72

**The Reality:** The democratization of artificial intelligence has dropped the cost of computation to near zero.1 Open-source tools and cloud applications require absolutely no coding knowledge, allowing bad actors to weaponize synthetic media against anyone with a public social media profile.12

In fact, the vast majority of deepfakes produced today do not target public figures; they target private citizens. Up to 90 to 95 percent of deepfake videos circulating online are categorized as Non-Consensual Intimate Imagery (NCII)—commonly known as deepfake pornography—which disproportionately targets everyday women, students, and minors to harass, humiliate, or extort them.76 Furthermore, voice cloning operations systematically target the elderly and ordinary parents, relying on tiny amounts of audio data scraped from public voicemails or local community videos.64 Deepfakes are no longer an elite threat; they are a localized, everyday danger.

### **Myth 3: "There are no legal consequences for creating deepfakes."**

The blistering speed of AI development has fostered a narrative that the technology exists in a complete regulatory vacuum. There is a pervasive myth that the internet operates as a "Wild West" for AI, where creators of malicious deepfakes are shielded by digital anonymity, jurisdictional hurdles, and a lack of specific cyber-laws.78

**The Reality:** The era of legal impunity is rapidly closing. While it is true that technology initially outpaced the law, legislative bodies across the globe are aggressively closing the gap. Victims of synthetic media abuse no longer have to rely exclusively on outdated defamation laws, which are notoriously difficult to prosecute.73

As of 2025, robust federal legislation in the United States has shifted the landscape entirely, moving the burden of accountability from the victim to both the creator of the deepfake and the digital platforms that host the content.48

#### **The TAKE IT DOWN Act of 2025**

For years, victims of deepfake abuse faced a labyrinthine legal process. Because the images were technically "fake" and computer-generated, traditional revenge porn laws often failed to apply, and social media platforms were shielded from liability.80 This legal paralysis ended on May 19, 2025, when the President of the United States signed the **TAKE IT DOWN Act** into law.76

The acronym stands for the *Tools to Address Known Exploitation by Immobilizing Technological Deepfakes on Websites and Networks Act*.48 The legislation marks a watershed moment in the governance of artificial intelligence, representing the first federal statute directly aimed at restricting and criminalizing harmful deepfakes.76 The Act systematically dismantles the legal loopholes previously exploited by bad actors through several aggressive mandates:

| Provision of the TAKE IT DOWN Act | Impact and Consequence |
| :---- | :---- |
| **Federal Criminalization** | Explicitly criminalizes the publication of, or the threat to publish, AI-generated digital forgeries without consent. It legally acknowledges that deepfakes cause identical psychological harm as real illicit imagery.78 |
| **Severe Criminal Penalties** | Individuals found guilty of sharing explicit deepfakes face heavy monetary fines and up to three years in federal prison.76 |
| **The 48-Hour Takedown Mandate** | Shifts massive accountability to technology companies. Social media platforms are federally mandated to remove offending deepfakes within 48 hours of receiving a victim report, or face Federal Trade Commission (FTC) enforcement.74 |
| **Enhanced Protection for Minors** | Bypasses the "reasonable expectation of privacy" standards required for adult claims, offering immediate, strict legal shielding for children targeted by AI bullying and exploitation.76 |

## ---

**Web Page 5: The Human Firewall—Prevention, Awareness, and Resources**

Legislation and sophisticated algorithmic detection tools represent the macro-level response to the deepfake epidemic. However, the very first line of defense remains the individual. Because synthetic media primarily exploits human trust, urgency, and social engineering, mitigating the threat requires a fundamental rewiring of our everyday digital behavior.55

Cybersecurity professionals emphasize that organizations, families, and individuals must immediately transition from a posture of "trust but verify" to **"verify, then trust."** This behavioral shift relies on establishing what is known as a "Human Firewall" through specific, highly actionable protocols.55

### **Step 1: Establish the Safe Word Protocol**

The single most effective defense against an AI voice-cloning or virtual kidnapping attack is a decidedly low-tech, analog solution: the family safe word.87

Families, close friends, and even corporate finance teams are strongly advised to establish a unique, pre-agreed phrase.61 This phrase should be easy to remember but impossible for an artificial intelligence program to scrape from the internet. Avoid using common passwords, pet names, street addresses, or high school mascots, as this information is easily found on public profiles.61

Crucially, the safe word must be shared exclusively in person or via end-to-end encrypted channels, and never discussed openly on social media.87 If a parent receives a panicked call from a child requesting immediate bail money, or if an employee receives a sudden, urgent wire request from a CEO over video chat, the immediate, trained response must be to demand the safe phrase.24 Because AI models lack access to offline, private memories, the scammer will be unable to produce the code, instantly shattering the digital illusion and preventing the fraud.91

### **Step 2: Implement Out-of-Band Verification**

Scammers rely on maintaining control of the communication environment. If a caller dodges the request for a safe word, gets angry at the request, or attempts to induce further panic to avoid answering, the recipient must immediately terminate the interaction.92 Do not stay on the line to argue or investigate.

The immediate next step is "out-of-band verification." This involves hanging up the phone and directly calling the person back using a trusted, saved telephone number from your own contacts, rather than relying on the incoming Caller ID.88 Hackers easily and routinely spoof Caller ID numbers to make it appear as though the call is originating from a legitimate source.66 Alternatively, attempt to communicate through a completely different medium—such as calling the person on a secure video platform like FaceTime if the initial contact was via standard cellular audio. Breaking the scammer's controlled environment breaks the scam.55

### **Step 3: Starve the Algorithm (Data Minimization)**

Generative AI is entirely dependent on data. It requires fuel to build its illusions. The vast majority of consumer-targeted deepfakes and voice clones are powered by the high-definition photos, video blogs, and voice notes that individuals willingly and consistently upload to public social media profiles.56

By aggressively locking down privacy settings, restricting profile visibility strictly to trusted real-world connections, and significantly reducing the volume of audio and video shared online, individuals can effectively cut off the raw materials that cybercriminals need to train their neural networks.95 This concept, known as data minimization, ensures that even if a scammer wishes to target you, they will lack the necessary acoustic and visual baseline to create a convincing clone.96

### **Step 4: Enforce Zero-Trust and Multi-Factor Authentication (MFA)**

In the corporate and financial spheres, visual and audio confirmation can no longer be deemed sufficient to authorize the transfer of assets, intellectual property, or sensitive data.55

Organizations and individuals alike must mandate Multi-Factor Authentication (MFA) across all critical accounts.55 This involves pairing a password with a physical, hardware-based security token (like a YubiKey) or an authenticator app that generates time-sensitive codes.55 If the Arup finance employee in Hong Kong had been required by corporate policy to input a physical security key in addition to receiving the video call authorization, the $25 million heist would have failed, regardless of how incredibly realistic the deepfaked executives appeared.98 An AI can clone a face, but it cannot digitally duplicate a piece of physical hardware sitting on a victim's desk.

### **Further Reading and Educational Resources**

To continue educating yourself, your family, or your students about the evolving landscape of synthetic media, please explore the following verified resources and initiatives:

* **MIT Center for Advanced Virtuality – *In Event of Moon Disaster*:** Explore the interactive art installation and access comprehensive teaching modules on media literacy and deepfake identification at the project's dedicated educational portal.53  
* **The Federal Trade Commission (FTC) – Voice Cloning Challenge:** Review the FTC's ongoing initiatives, consumer alerts, and competitive challenges aimed at developing new technologies to detect and combat malicious voice cloning.39  
* **National Cybersecurity Alliance (NCA):** Access practical guides, tip sheets on setting up family safe words, and comprehensive strategies for reducing your digital footprint to prevent synthetic identity theft.103  
* **The Partnership on AI – Responsible Practices for Synthetic Media:** A vital framework for creators, researchers, and institutions detailing the ethical deployment of AI-generated content, focusing on consent and transparency.105

#### **引用的著作**

1. A Brief History of Deepfakes \- Reality Defender, 檢索日期：4月 19, 2026， [https://www.realitydefender.com/insights/history-of-deepfakes](https://www.realitydefender.com/insights/history-of-deepfakes)  
2. Cyber Case Study: $25 Million Deepfake Scam \- CoverLink Insurance, 檢索日期：4月 19, 2026， [https://coverlink.com/case-study/case-study-25-million-deepfake-scam/](https://coverlink.com/case-study/case-study-25-million-deepfake-scam/)  
3. Why Someone With ALS Turned to AI to Bank Their Voice \- GoodRx, 檢索日期：4月 19, 2026， [https://www.goodrx.com/conditions/als/ai-voice-banking-for-als](https://www.goodrx.com/conditions/als/ai-voice-banking-for-als)  
4. Experience: scammers used AI to fake my daughter's kidnap | Family \- The Guardian, 檢索日期：4月 19, 2026， [https://www.theguardian.com/lifeandstyle/2023/aug/04/experience-scammers-used-ai-to-fake-my-daughters-kidnap](https://www.theguardian.com/lifeandstyle/2023/aug/04/experience-scammers-used-ai-to-fake-my-daughters-kidnap)  
5. Maker Faire Rome HOW A.I. HELPED VAL KILMER BE IN 'TOP GUN: MAVERICK', 檢索日期：4月 19, 2026， [https://makerfairerome.eu/en/blog/how-a-i-helped-val-kilmer-be-in-top-gun-maverick/](https://makerfairerome.eu/en/blog/how-a-i-helped-val-kilmer-be-in-top-gun-maverick/)  
6. Disney Made a Movie Quality AI Tool That Automatically Makes Actors Look Younger (or Older) \- Gizmodo, 檢索日期：4月 19, 2026， [https://gizmodo.com/disney-ai-art-vfx-visual-effects-de-age-younger-older-1849835548](https://gizmodo.com/disney-ai-art-vfx-visual-effects-de-age-younger-older-1849835548)  
7. "Deepfakes Generated by Generative Adversarial Networks" by Olympia A. Paul \- Georgia Southern Commons, 檢索日期：4月 19, 2026， [https://digitalcommons.georgiasouthern.edu/honors-theses/671/](https://digitalcommons.georgiasouthern.edu/honors-theses/671/)  
8. Deepfake \- Wikipedia, 檢索日期：4月 19, 2026， [https://en.wikipedia.org/wiki/Deepfake](https://en.wikipedia.org/wiki/Deepfake)  
9. Deepfakes, explained | MIT Sloan, 檢索日期：4月 19, 2026， [https://mitsloan.mit.edu/ideas-made-to-matter/deepfakes-explained](https://mitsloan.mit.edu/ideas-made-to-matter/deepfakes-explained)  
10. Deepfakes leveled up in 2025: Here's what's coming next \- University at Buffalo, 檢索日期：4月 19, 2026， [https://www.buffalo.edu/home/story-repository.host.html/content/shared/university/news/ub-reporter-articles/stories/2026/01/lyu-conversation-deep-fakes-2026.detail.html](https://www.buffalo.edu/home/story-repository.host.html/content/shared/university/news/ub-reporter-articles/stories/2026/01/lyu-conversation-deep-fakes-2026.detail.html)  
11. AI Voice Cloning Fraud Statistics 2026: Alarming Trends \- SQ Magazine, 檢索日期：4月 19, 2026， [https://sqmagazine.co.uk/ai-voice-cloning-fraud-statistics/](https://sqmagazine.co.uk/ai-voice-cloning-fraud-statistics/)  
12. How AI Voice Cloning and Deepfake Technology Actually Works \- SoftwareSeni, 檢索日期：4月 19, 2026， [https://www.softwareseni.com/how-ai-voice-cloning-and-deepfake-technology-actually-works/](https://www.softwareseni.com/how-ai-voice-cloning-and-deepfake-technology-actually-works/)  
13. What is a GAN? \- Generative Adversarial Networks Explained \- AWS, 檢索日期：4月 19, 2026， [https://aws.amazon.com/what-is/gan/](https://aws.amazon.com/what-is/gan/)  
14. Deepfakes: Face synthesis with GANs and Autoencoders \- AI Summer, 檢索日期：4月 19, 2026， [https://theaisummer.com/deepfakes/](https://theaisummer.com/deepfakes/)  
15. Deepfake (Generative adversarial network) \- CVisionLab, 檢索日期：4月 19, 2026， [https://www.cvisionlab.com/cases/deepfake-gan/](https://www.cvisionlab.com/cases/deepfake-gan/)  
16. GANs Explained Simply\!. Introduction | by Tayyib Ul Hassan Gondal | Medium, 檢索日期：4月 19, 2026， [https://medium.com/@tayyibgondal2003/gans-explained-simply-d9ecd6d19708](https://medium.com/@tayyibgondal2003/gans-explained-simply-d9ecd6d19708)  
17. How are GANs typically used inside AI deepfake architectures? \- Milvus, 檢索日期：4月 19, 2026， [https://milvus.io/ai-quick-reference/how-are-gans-typically-used-inside-ai-deepfake-architectures](https://milvus.io/ai-quick-reference/how-are-gans-typically-used-inside-ai-deepfake-architectures)  
18. How Do Deepfakes Work? The 2026 Business Guide | HyperVerge, 檢索日期：4月 19, 2026， [https://hyperverge.co/blog/how-do-deepfakes-work/](https://hyperverge.co/blog/how-do-deepfakes-work/)  
19. Understanding the Technology Behind DeepFakes \- Alan Zucconi, 檢索日期：4月 19, 2026， [https://www.alanzucconi.com/2018/03/14/understanding-the-technology-behind-deepfakes/](https://www.alanzucconi.com/2018/03/14/understanding-the-technology-behind-deepfakes/)  
20. What Is Deepfake Technology? A Comprehensive Guide For 2025 \- Bestarion, 檢索日期：4月 19, 2026， [https://bestarion.com/what-is-deepfake-technology/](https://bestarion.com/what-is-deepfake-technology/)  
21. The Rise of Deepfakes and Voice Cloning \- SESTEK, 檢索日期：4月 19, 2026， [https://www.sestek.com/the-rise-of-deepfakes-and-voice-cloning-blog](https://www.sestek.com/the-rise-of-deepfakes-and-voice-cloning-blog)  
22. Understanding AI Voice Cloning: What, Why, and How | Resemble AI, 檢索日期：4月 19, 2026， [https://www.resemble.ai/understanding-ai-voice-cloning/](https://www.resemble.ai/understanding-ai-voice-cloning/)  
23. Audio Deepfakes: Cutting-Edge Tech with Cutting-Edge Risks | Insights & Events | Bradley, 檢索日期：4月 19, 2026， [https://www.bradley.com/insights/publications/2024/01/audio-deepfakes-cutting-edge-tech-with-cutting-edge-risks](https://www.bradley.com/insights/publications/2024/01/audio-deepfakes-cutting-edge-tech-with-cutting-edge-risks)  
24. Safe Phrases: Stay safe against AI voice cloning \- Starling Bank, 檢索日期：4月 19, 2026， [https://www.starlingbank.com/safe-phrases/](https://www.starlingbank.com/safe-phrases/)  
25. Neural Voice Cloning with a Few Samples \- NIPS, 檢索日期：4月 19, 2026， [http://papers.neurips.cc/paper/8206-neural-voice-cloning-with-a-few-samples.pdf](http://papers.neurips.cc/paper/8206-neural-voice-cloning-with-a-few-samples.pdf)  
26. The VOICE- Real-Time Voice Cloning | by Akash Rawat | Analytics Vidhya | Medium, 檢索日期：4月 19, 2026， [https://medium.com/analytics-vidhya/the-voice-real-time-voice-cloning-b7815afd6869](https://medium.com/analytics-vidhya/the-voice-real-time-voice-cloning-b7815afd6869)  
27. Data driven: AI Voice Cloning \- WebThesis \- Politecnico di Torino, 檢索日期：4月 19, 2026， [https://webthesis.biblio.polito.it/27738/1/tesi.pdf](https://webthesis.biblio.polito.it/27738/1/tesi.pdf)  
28. The Bright Side of Deepfakes: How AI Is Being Used for Good \- Identity.org, 檢索日期：4月 19, 2026， [https://www.identity.org/the-bright-side-of-deepfakes/](https://www.identity.org/the-bright-side-of-deepfakes/)  
29. Synthetic Media and the Future of Work: How Deepfakes Improve Office Life \- Respeecher, 檢索日期：4月 19, 2026， [https://respeecher.medium.com/synthetic-media-and-the-future-of-work-how-deepfakes-improve-office-life-4c53f0441c11](https://respeecher.medium.com/synthetic-media-and-the-future-of-work-how-deepfakes-improve-office-life-4c53f0441c11)  
30. Positive Applications and Benefits of Deepfakes \- DataArt, 檢索日期：4月 19, 2026， [https://www.dataart.com/blog/positive-applications-for-deepfake-technology-by-max-kalmykov](https://www.dataart.com/blog/positive-applications-for-deepfake-technology-by-max-kalmykov)  
31. Revealed: how they brought back Luke Skywalker for 'The Mandalorian' \- befores & afters, 檢索日期：4月 19, 2026， [https://beforesandafters.com/2021/08/25/revealed-how-they-brought-back-luke-skywalker-for-the-mandalorian/](https://beforesandafters.com/2021/08/25/revealed-how-they-brought-back-luke-skywalker-for-the-mandalorian/)  
32. The Star Wars deepfake so incredible the creator got hired by Lucasfilm | Creative Bloq, 檢索日期：4月 19, 2026， [https://www.creativebloq.com/news/star-wars-deepfake](https://www.creativebloq.com/news/star-wars-deepfake)  
33. How Respeecher's Voice Cloning Brought Young Luke Skywalker to Life in The Mandalorian, 檢索日期：4月 19, 2026， [https://www.respeecher.com/case-studies/respeecher-synthesized-younger-luke-skywalkers-voice-disneys-mandalorian](https://www.respeecher.com/case-studies/respeecher-synthesized-younger-luke-skywalkers-voice-disneys-mandalorian)  
34. How Star Wars Brought Young Luke Skywalker Back to Life: The Complete Guide to AI, CGI & Voice Cloning \- Theory Sabers, 檢索日期：4月 19, 2026， [https://www.theorysabers.com/blogs/article/young-luke-skywalker-explored](https://www.theorysabers.com/blogs/article/young-luke-skywalker-explored)  
35. Respeecher synthesized a younger Luke Skywalker's voice for Disney+'s The Mandalorian, 檢索日期：4月 19, 2026， [https://respeecher.medium.com/respeecher-synthesized-a-younger-luke-skywalkers-voice-for-disney-s-the-mandalorian-c865610f741f](https://respeecher.medium.com/respeecher-synthesized-a-younger-luke-skywalkers-voice-for-disney-s-the-mandalorian-c865610f741f)  
36. Deepfakes in the service of the film industry. | by Bartek Rozbicki \- Medium, 檢索日期：4月 19, 2026， [https://xrhumanity.medium.com/deepfakes-in-the-service-of-the-film-industry-8c46b950f250](https://xrhumanity.medium.com/deepfakes-in-the-service-of-the-film-industry-8c46b950f250)  
37. 'Shamook', known for their Deepfake fix of Luke, was hired by Lucasfilm several months ago as Senior Facial Capture Artist. : r/saltierthancrait \- Reddit, 檢索日期：4月 19, 2026， [https://www.reddit.com/r/saltierthancrait/comments/oslkk4/shamook\_known\_for\_their\_deepfake\_fix\_of\_luke\_was/](https://www.reddit.com/r/saltierthancrait/comments/oslkk4/shamook_known_for_their_deepfake_fix_of_luke_was/)  
38. Voice Cloning Benefits \- Meegle, 檢索日期：4月 19, 2026， [https://www.meegle.com/en\_us/topics/voice-cloning/voice-cloning-benefits](https://www.meegle.com/en_us/topics/voice-cloning/voice-cloning-benefits)  
39. Preventing the Harms of AI-enabled Voice Cloning | Federal Trade Commission, 檢索日期：4月 19, 2026， [https://www.ftc.gov/policy/advocacy-research/tech-at-ftc/2023/11/preventing-harms-ai-enabled-voice-cloning](https://www.ftc.gov/policy/advocacy-research/tech-at-ftc/2023/11/preventing-harms-ai-enabled-voice-cloning)  
40. The Power of Ethical Voice Cloning Shown by LALAL.AI, 檢索日期：4月 19, 2026， [https://www.lalal.ai/blog/ethical-voice-cloning/](https://www.lalal.ai/blog/ethical-voice-cloning/)  
41. Voice Banking \- Your ALS Guide, 檢索日期：4月 19, 2026， [https://www.youralsguide.com/voice-banking.html](https://www.youralsguide.com/voice-banking.html)  
42. Innovative technologies empowering persons living with ALS to reclaim their voice \- English \- ALS Pathways, 檢索日期：4月 19, 2026， [https://alspathways.ca/als-community-stories/innovative-technologies-empowering-persons-living-with-als-to-reclaim-their-voice/](https://alspathways.ca/als-community-stories/innovative-technologies-empowering-persons-living-with-als-to-reclaim-their-voice/)  
43. Mass. woman with ALS will read to her grandchildren well after she's gone \- YouTube, 檢索日期：4月 19, 2026， [https://www.youtube.com/watch?v=qiF\_mGeQ8nU](https://www.youtube.com/watch?v=qiF_mGeQ8nU)  
44. Hear Val Kilmer's voice, re-created by AI after throat cancer took it away \- CNET, 檢索日期：4月 19, 2026， [https://www.cnet.com/culture/entertainment/hear-val-kilmers-voice-re-created-by-ai-after-throat-cancer-took-it-away/](https://www.cnet.com/culture/entertainment/hear-val-kilmers-voice-re-created-by-ai-after-throat-cancer-took-it-away/)  
45. Irish-founded start-up behind Top Gun: Maverick tech acquired by Spotify \- Silicon Republic, 檢索日期：4月 19, 2026， [https://www.siliconrepublic.com/start-ups/spotify-sonantic-ai-voice-val-kilmer-top-gun-maverick](https://www.siliconrepublic.com/start-ups/spotify-sonantic-ai-voice-val-kilmer-top-gun-maverick)  
46. The British start-up that's given Val Kilmer his voice back \- Oral Cancer News, 檢索日期：4月 19, 2026， [https://oralcancernews.org/wp/the-british-start-up-thats-given-val-kilmer-his-voice-back/](https://oralcancernews.org/wp/the-british-start-up-thats-given-val-kilmer-his-voice-back/)  
47. Speech AI Company, Sonantic, Gives Val Kilmer His Voice Back \- AiThority, 檢索日期：4月 19, 2026， [https://aithority.com/speech/speech-recognition/speech-ai-company-sonantic-gives-val-kilmer-his-voice-back/](https://aithority.com/speech/speech-recognition/speech-ai-company-sonantic-gives-val-kilmer-his-voice-back/)  
48. Reckoning With the Rise of Deepfakes | The Regulatory Review, 檢索日期：4月 19, 2026， [https://www.theregreview.org/2025/06/14/seminar-reckoning-with-the-rise-of-deepfakes/](https://www.theregreview.org/2025/06/14/seminar-reckoning-with-the-rise-of-deepfakes/)  
49. Deepfake Impacts on Education & How to Prepare \- James Cook University Singapore, 檢索日期：4月 19, 2026， [https://www.jcu.edu.sg/news/releases/the-impacts-of-deepfakes-on-higher-education-and-how-we-can-prepare-for-it](https://www.jcu.edu.sg/news/releases/the-impacts-of-deepfakes-on-higher-education-and-how-we-can-prepare-for-it)  
50. Tackling the misinformation epidemic with “In Event of Moon Disaster” | MIT News, 檢索日期：4月 19, 2026， [https://news.mit.edu/2020/mit-tackles-misinformation-in-event-of-moon-disaster-0720](https://news.mit.edu/2020/mit-tackles-misinformation-in-event-of-moon-disaster-0720)  
51. In Event of Moon Disaster \- MIT \- Docubase, 檢索日期：4月 19, 2026， [https://docubase.mit.edu/project/in-event-of-moon-disaster/](https://docubase.mit.edu/project/in-event-of-moon-disaster/)  
52. Stranding astronauts on the moon \- Kulturtechniken 4.0 \- Goethe-Institut, 檢索日期：4月 19, 2026， [https://www.goethe.de/prj/k40/en/fil/moo.html](https://www.goethe.de/prj/k40/en/fil/moo.html)  
53. MIT art installation aims to empower a more discerning public, 檢索日期：4月 19, 2026， [https://news.mit.edu/2019/mit-apollo-deepfake-art-installation-aims-to-empower-more-discerning-public-1125](https://news.mit.edu/2019/mit-apollo-deepfake-art-installation-aims-to-empower-more-discerning-public-1125)  
54. In Event of Moon Disaster \- Arts at MIT, 檢索日期：4月 19, 2026， [https://arts.mit.edu/in-event-of-moon-disaster/](https://arts.mit.edu/in-event-of-moon-disaster/)  
55. How to Prevent Costly AI Voice Cloning Scams \- Adaptive Security, 檢索日期：4月 19, 2026， [https://www.adaptivesecurity.com/blog/voice-clone-scam-defense](https://www.adaptivesecurity.com/blog/voice-clone-scam-defense)  
56. AI Scam Alert: How Fraudsters Are Mimicking Family Voices in 2026 | Old National Bank, 檢索日期：4月 19, 2026， [https://www.oldnational.com/resources/insights/ai-scam-alert-how-fraudsters-are-mimicking-family-voices/](https://www.oldnational.com/resources/insights/ai-scam-alert-how-fraudsters-are-mimicking-family-voices/)  
57. Arup Deekfake Scam Forensic Analysis – Cyber \- University of Hawaiʻi–West Oʻahu, 檢索日期：4月 19, 2026， [https://westoahu.hawaii.edu/cyber/forensics-weekly-executive-summmaries/arup-deekfake-scam-forensic-analysis/](https://westoahu.hawaii.edu/cyber/forensics-weekly-executive-summmaries/arup-deekfake-scam-forensic-analysis/)  
58. Deepfake video conference convinces employee to send $25M to scammers \- SC Media, 檢索日期：4月 19, 2026， [https://www.scworld.com/news/deepfake-video-conference-convinces-employee-to-send-25m-to-scammers](https://www.scworld.com/news/deepfake-video-conference-convinces-employee-to-send-25m-to-scammers)  
59. $25 Million Deepfake Scam: The Ultimate Con? \- Trustpair, 檢索日期：4月 19, 2026， [https://trustpair.com/blog/25-million-deepfake-scam-the-ultimate-con/](https://trustpair.com/blog/25-million-deepfake-scam-the-ultimate-con/)  
60. Cybercrime: Lessons learned from a $25m deepfake attack \- The World Economic Forum, 檢索日期：4月 19, 2026， [https://www.weforum.org/stories/2025/02/deepfake-ai-cybercrime-arup/](https://www.weforum.org/stories/2025/02/deepfake-ai-cybercrime-arup/)  
61. AI voice scams are on the rise. Here's how to protect yourself. \- CBS News, 檢索日期：4月 19, 2026， [https://www.cbsnews.com/news/elder-scams-family-safe-word/](https://www.cbsnews.com/news/elder-scams-family-safe-word/)  
62. Her grandson's voice said he was under arrest. This senior was almost scammed with suspected AI voice cloning \- CBC, 檢索日期：4月 19, 2026， [https://www.cbc.ca/news/marketplace/marketplace-ai-voice-scam-1.7486437](https://www.cbc.ca/news/marketplace/marketplace-ai-voice-scam-1.7486437)  
63. Scammers use AI to enhance their family emergency schemes \- FTC Consumer Advice, 檢索日期：4月 19, 2026， [https://consumer.ftc.gov/consumer-alerts/2023/03/scammers-use-ai-enhance-their-family-emergency-schemes](https://consumer.ftc.gov/consumer-alerts/2023/03/scammers-use-ai-enhance-their-family-emergency-schemes)  
64. “I swear it was her cry”: How AI tricked a woman into believing her sister was kidnapped \- FOX 5 New York, 檢索日期：4月 19, 2026， [https://www.fox5ny.com/news/woman-targeted-terrifying-ai-assisted-kidnapping-scam](https://www.fox5ny.com/news/woman-targeted-terrifying-ai-assisted-kidnapping-scam)  
65. US mother gets call from 'kidnapped daughter' – but it's really an AI scam \- The Guardian, 檢索日期：4月 19, 2026， [https://www.theguardian.com/us-news/2023/jun/14/ai-kidnapping-scam-senate-hearing-jennifer-destefano](https://www.theguardian.com/us-news/2023/jun/14/ai-kidnapping-scam-senate-hearing-jennifer-destefano)  
66. A True Story of a Grandparent "Kidnapping" Scam \- American Bar Association, 檢索日期：4月 19, 2026， [https://www.americanbar.org/groups/senior\_lawyers/resources/voice-of-experience/2026-march/grandparent-kidnapping-scam/](https://www.americanbar.org/groups/senior_lawyers/resources/voice-of-experience/2026-march/grandparent-kidnapping-scam/)  
67. United States Senate Written Statement of Jennifer DeStefano Abuses of Artificial Intelligence June 13, 2023, 檢索日期：4月 19, 2026， [https://www.judiciary.senate.gov/imo/media/doc/2023-06-13%20PM%20-%20Testimony%20-%20DeStefano.pdf](https://www.judiciary.senate.gov/imo/media/doc/2023-06-13%20PM%20-%20Testimony%20-%20DeStefano.pdf)  
68. Artificial intelligence, deepfakes, and the uncertain future of truth \- Brookings Institution, 檢索日期：4月 19, 2026， [https://www.brookings.edu/articles/artificial-intelligence-deepfakes-and-the-uncertain-future-of-truth/](https://www.brookings.edu/articles/artificial-intelligence-deepfakes-and-the-uncertain-future-of-truth/)  
69. Artificial Intelligence Scam Tips \- DCWP \- NYC.gov, 檢索日期：4月 19, 2026， [https://www.nyc.gov/site/dca/consumers/artificial-intelligence-scam-tips.page](https://www.nyc.gov/site/dca/consumers/artificial-intelligence-scam-tips.page)  
70. Deepfakes: Myths, Facts, and What Really Matters \- Reality Defender, 檢索日期：4月 19, 2026， [https://www.realitydefender.com/insights/deepfake-myths-and-facts](https://www.realitydefender.com/insights/deepfake-myths-and-facts)  
71. Fooled twice: People cannot detect deepfakes but think they can \- PMC, 檢索日期：4月 19, 2026， [https://pmc.ncbi.nlm.nih.gov/articles/PMC8602050/](https://pmc.ncbi.nlm.nih.gov/articles/PMC8602050/)  
72. Recycle-GAN: The Next Step in Deepfakes \- Sites at Dartmouth, 檢索日期：4月 19, 2026， [https://sites.dartmouth.edu/dujs/2018/10/15/recycle-gan-the-next-step-in-deepfakes/](https://sites.dartmouth.edu/dujs/2018/10/15/recycle-gan-the-next-step-in-deepfakes/)  
73. Understanding Deepfakes: Technology, Threats, and Legal Reform | MTLR, 檢索日期：4月 19, 2026， [https://mttlr.org/2025/04/understanding-deepfakes-technology-threats-and-legal-reform/](https://mttlr.org/2025/04/understanding-deepfakes-technology-threats-and-legal-reform/)  
74. Congress Passes Take It Down Act, Imposing New Burdens on Platforms to Establish a Takedown Process for Nonconsensual Intimate I, 檢索日期：4月 19, 2026， [https://www.willkie.com/publications/2025/05/congress-passes-take-it-down-act](https://www.willkie.com/publications/2025/05/congress-passes-take-it-down-act)  
75. Ethical Boundaries of Deepfake Technology in 2025 | Resemble AI, 檢索日期：4月 19, 2026， [https://www.resemble.ai/deepfake-technology-ethical-implications/](https://www.resemble.ai/deepfake-technology-ethical-implications/)  
76. Deepfake Regulations: AI and Deepfake Laws of 2025, 檢索日期：4月 19, 2026， [https://regulaforensics.com/blog/deepfake-regulations/](https://regulaforensics.com/blog/deepfake-regulations/)  
77. The Take It Down Act shows the fragmentation of policies addressing deepfakes and generative AI \- LSE Blogs, 檢索日期：4月 19, 2026， [https://blogs.lse.ac.uk/usappblog/2025/07/10/the-take-it-down-act-shows-the-fragmentation-of-policies-addressing-deepfakes-and-generative-ai/](https://blogs.lse.ac.uk/usappblog/2025/07/10/the-take-it-down-act-shows-the-fragmentation-of-policies-addressing-deepfakes-and-generative-ai/)  
78. Deepfake Myths | University College Cork, 檢索日期：4月 19, 2026， [https://www.ucc.ie/en/deepfake-real-harms/myths/](https://www.ucc.ie/en/deepfake-real-harms/myths/)  
79. The Deeply Complicated Issues Surrounding Deepfakes \- New York State Bar Association, 檢索日期：4月 19, 2026， [https://nysba.org/the-deeply-complicated-issues-surrounding-deepfakes/](https://nysba.org/the-deeply-complicated-issues-surrounding-deepfakes/)  
80. Congress's Attempt to Criminalize Nonconsensual Intimate Imagery: The Benefits and Potential Shortcomings of the TAKE IT DOWN Act \- National Association of Attorneys General, 檢索日期：4月 19, 2026， [https://www.naag.org/attorney-general-journal/congresss-attempt-to-criminalize-nonconsensual-intimate-imagery-the-benefits-and-potential-shortcomings-of-the-take-it-down-act/](https://www.naag.org/attorney-general-journal/congresss-attempt-to-criminalize-nonconsensual-intimate-imagery-the-benefits-and-potential-shortcomings-of-the-take-it-down-act/)  
81. Deepfakes are Taking Over Social Media: Can the Law Keep Up?, 檢索日期：4月 19, 2026， [https://law.unh.edu/sites/default/files/media/2022/06/nagumotu\_pp113-157.pdf](https://law.unh.edu/sites/default/files/media/2022/06/nagumotu_pp113-157.pdf)  
82. TAKE IT DOWN Act \- Wikipedia, 檢索日期：4月 19, 2026， [https://en.wikipedia.org/wiki/TAKE\_IT\_DOWN\_Act](https://en.wikipedia.org/wiki/TAKE_IT_DOWN_Act)  
83. 'Take It Down Act' Requires Online Platforms To Remove Unauthorized Intimate Images and Deepfakes When Notified | Insights | Skadden, Arps, Slate, Meagher & Flom LLP, 檢索日期：4月 19, 2026， [https://www.skadden.com/insights/publications/2025/06/take-it-down-act](https://www.skadden.com/insights/publications/2025/06/take-it-down-act)  
84. Take It Down Act Passes the House and Heads to President's Desk \- Maria Salazar, 檢索日期：4月 19, 2026， [https://salazar.house.gov/media/press-releases/take-it-down-act-passes-house-and-heads-presidents-desk](https://salazar.house.gov/media/press-releases/take-it-down-act-passes-house-and-heads-presidents-desk)  
85. Protect yourself from deepfakes \- UCLA Health Information Technology, 檢索日期：4月 19, 2026， [https://it.uclahealth.org/protect-yourself-from-deepfakes](https://it.uclahealth.org/protect-yourself-from-deepfakes)  
86. Deepfakes and deception: Building a human firewall against AI-powered attacks \- Okta, 檢索日期：4月 19, 2026， [https://www.okta.com/newsroom/articles/deepfakes-and-deception--building-a-human-firewall-against-ai-po/](https://www.okta.com/newsroom/articles/deepfakes-and-deception--building-a-human-firewall-against-ai-po/)  
87. Why Your Family and Coworkers Need a Safe Word in the Age of AI, 檢索日期：4月 19, 2026， [https://www.staysafeonline.org/articles/why-your-family-and-coworkers-need-a-safe-word-in-the-age-of-ai](https://www.staysafeonline.org/articles/why-your-family-and-coworkers-need-a-safe-word-in-the-age-of-ai)  
88. Why Your Family and Coworkers Need a Safe Word in the Age of AI \- Nashville.gov, 檢索日期：4月 19, 2026， [https://www.nashville.gov/sites/default/files/2025-07/2025-07-Information-Security-Newsletter.pdf?ct=1752148458](https://www.nashville.gov/sites/default/files/2025-07/2025-07-Information-Security-Newsletter.pdf?ct=1752148458)  
89. How you can protect yourself from AI voice cloning scams \- Webster First Federal Credit Union, 檢索日期：4月 19, 2026， [https://www.websterfirst.com/blog/ai-voice-cloning-scams/](https://www.websterfirst.com/blog/ai-voice-cloning-scams/)  
90. Safe Word | AI Fools \- National Cybersecurity Alliance, 檢索日期：4月 19, 2026， [https://www.staysafeonline.org/campaigns/safeword](https://www.staysafeonline.org/campaigns/safeword)  
91. How to Protect Executives and Their Families from AI Voice Cloning and Deepfake Scams, 檢索日期：4月 19, 2026， [https://vanishid.com/resources/blog/ai-voice-cloning-deepfake-protection/](https://vanishid.com/resources/blog/ai-voice-cloning-deepfake-protection/)  
92. A Guide to Deepfake Scams and AI Voice Spoofing \- McAfee, 檢索日期：4月 19, 2026， [https://www.mcafee.com/learn/a-guide-to-deepfake-scams-and-ai-voice-spoofing/](https://www.mcafee.com/learn/a-guide-to-deepfake-scams-and-ai-voice-spoofing/)  
93. 檢索日期：4月 19, 2026， [https://www.starlingbank.com/safe-phrases/\#:\~:text=End%20the%20call%20and%20do,they%20sound%20different%20than%20normal.](https://www.starlingbank.com/safe-phrases/#:~:text=End%20the%20call%20and%20do,they%20sound%20different%20than%20normal.)  
94. Deepfakes & Voice Cloning: How to Spot AI Imposter Scams Before They Cost You, 檢索日期：4月 19, 2026， [https://www.countrybank.com/deepfakes-voice-cloning-how-to-spot-ai-imposter-scams-before-they-cost-you/](https://www.countrybank.com/deepfakes-voice-cloning-how-to-spot-ai-imposter-scams-before-they-cost-you/)  
95. How to Protect Yourself Against Deepfakes \- National Cybersecurity Alliance, 檢索日期：4月 19, 2026， [https://www.staysafeonline.org/articles/how-to-protect-yourself-against-deepfakes](https://www.staysafeonline.org/articles/how-to-protect-yourself-against-deepfakes)  
96. How Fraudsters Use AI: Deepfakes, Voice Cloning, and More | Consumers National Bank, 檢索日期：4月 19, 2026， [https://www.consumers.bank/About-Us/Blog/how-fraudsters-use-ai-deepfakes-voice-cloning-and-more](https://www.consumers.bank/About-Us/Blog/how-fraudsters-use-ai-deepfakes-voice-cloning-and-more)  
97. Simple Trick to Stay Safe from Deepfake Scams | \#experttalks \- YouTube, 檢索日期：4月 19, 2026， [https://www.youtube.com/watch?v=jcP7WK4J5PI](https://www.youtube.com/watch?v=jcP7WK4J5PI)  
98. Deepfake Video Call Security: How to Spot and Stop Scams, 檢索日期：4月 19, 2026， [https://www.adaptivesecurity.com/blog/deepfake-video-call-security-guide](https://www.adaptivesecurity.com/blog/deepfake-video-call-security-guide)  
99. Five cybersecurity tips to protect yourself from scams and deepfakes \- CSIRO, 檢索日期：4月 19, 2026， [https://www.csiro.au/en/news/All/Articles/2024/December/Cybersecurity-top-tips](https://www.csiro.au/en/news/All/Articles/2024/December/Cybersecurity-top-tips)  
100. Arup Deepfake Scam: How $25M Was Stolen via Video Call \- Adaptive Security, 檢索日期：4月 19, 2026， [https://www.adaptivesecurity.com/blog/arup-deepfake-scam-attack](https://www.adaptivesecurity.com/blog/arup-deepfake-scam-attack)  
101. Media Literacy in the Age of Deepfakes \- MIT, 檢索日期：4月 19, 2026， [https://deepfakes.virtuality.mit.edu/](https://deepfakes.virtuality.mit.edu/)  
102. The FTC Voice Cloning Challenge | Federal Trade Commission, 檢索日期：4月 19, 2026， [https://www.ftc.gov/news-events/contests/ftc-voice-cloning-challenge](https://www.ftc.gov/news-events/contests/ftc-voice-cloning-challenge)  
103. National Cybersecurity Awareness Month: How to Protect Yourself from Deepfakes | Information Technology \- Harvard Business School, 檢索日期：4月 19, 2026， [https://www.hbs.edu/information-technology/about-us/news-updates/cam-2025-week-1](https://www.hbs.edu/information-technology/about-us/news-updates/cam-2025-week-1)  
104. Why Your Family and Coworkers Need a Safe Word in the Age of AI, 檢索日期：4月 19, 2026， [https://www.trincoll.edu/lits/wp-content/uploads/sites/14/2025/03/NCA\_TipSheet\_AIF\_Safewords.pdf](https://www.trincoll.edu/lits/wp-content/uploads/sites/14/2025/03/NCA_TipSheet_AIF_Safewords.pdf)  
105. 檢索日期：4月 19, 2026， [https://syntheticmedia.partnershiponai.org/\#:\~:text=The%20PAI%20Framework%20provides%20clear,isn't%20real%20online.%E2%80%9D](https://syntheticmedia.partnershiponai.org/#:~:text=The%20PAI%20Framework%20provides%20clear,isn't%20real%20online.%E2%80%9D)  
106. PAI's Responsible Practices for Synthetic Media, 檢索日期：4月 19, 2026， [https://syntheticmedia.partnershiponai.org/](https://syntheticmedia.partnershiponai.org/)