<script lang="ts">
    import "../../app.css";
    import { base } from "$app/paths";

    const faqs = [
        {
            q: "Why is this project happening?",
            a: "Recently, research interest in AI for scientific laboratories is high. We suspect that although AI has potential to assist in laboratory workflows, safety monitoring, and notebooks/record-keeping, current state-of-the-art models likely have some critical limitations in understanding the scientific intentions and purpose behind laboratory activities. This project's goal is to use videos of ecologically valid scientific laboratory activities to evaluate AI models' understanding. Because we want this evaluation to stay grounded in real scientific research, we are actively seeking collaborators in the sciences at the University of Minnesota.",
        },
        {
            q: "What does becoming a co-author involve?",
            a: "If you're interested in co-authoring a publication on this project, we would ask you to verify and edit the multiple choice questions that will be used to evaluate models. (Co-authors will also need to make an account on OpenReview before submission.) Co-authors with scientific expertise are very much needed to ensure the accuracy and validity of the evaluation, so we encourage you to co-author if you are interested!",
        },
        {
            q: "What data will you collect?",
            a: "We will collect first-person (point-of-view) video data of your regular research activities in the lab (i.e., you would do your normally planned research activities, but record them) while you speak some of your thoughts out loud. We will use this data to create a test to evaluate AI models' scientific understanding: based on some video footage of your research activities, we will judge AI model ability by how well they answer questions about what you were doing and why.",
        },
        {
            q: "Who owns my data?",
            a: "Workflow Data will be jointly owned by PI Dongyeop Kang and your PI, referred to here as the Contributor PI. No Workflow Data will be publicly released without consent from you and your PI. You may participate in the project without consenting to public release of your Workflow Data.",
        },
        {
            q: "What does Workflow Data include?",
            a: "Workflow Data includes materials collected through workflow recordings and interviews. This may include recorded workflow videos, interview content, workflow related knowledge, work in progress writing, reference papers, notes, and other materials shared to explain your research process.",
        },
        {
            q: "What is Annotation Data?",
            a: "Annotation Data refers to additional benchmarking materials created by Kang Lab after data collection, such as causal link annotations, benchmark questions, benchmark answers, and related evaluation labels. Annotation Data is separate from Workflow Data. Annotation Data may be released through publications or benchmark resources, while private Workflow Data will not be publicly released without the required consent.",
        },
        {
            q: "Will my data contain personally identifiable information?",
            a: "We will not publicly release personally identifiable information. We ask that you avoid recording personally identifiable information whenever possible. If personally identifiable information appears in collected materials, it will be removed or redacted before any broader sharing or release.",
        },
        {
            q: "What data may be publicly released?",
            a: "Workflow Data will not be publicly released without consent from you and your PI. Additional Annotation Data created by Kang Lab for AI benchmarking, such as causal links, benchmark questions, and benchmark answers, may be released as part of a publication or benchmark resource. Any release will exclude personally identifiable information and should not disclose private Workflow Data unless the required consent has been obtained.",
        },
        {
            q: "Will my data be used to train AI models?",
            a: "The current purpose of the collected data is to evaluate existing AI models on their understanding of scientific research workflows, not to train AI models. If a future use case involves model training, PI Kang will take responsibility for contacting the Contributor PI and obtaining explicit agreement before that use. Until that agreement is obtained, the data will not be used for model training.",
        },
    ];

    let openIndex: number | null = $state(null);

    function toggle(i: number) {
        openIndex = openIndex === i ? null : i;
    }
</script>

<svelte:head>
    <title>Participate | User-Aware AI</title>
</svelte:head>

<div class="page">
    <header class="nav-wrapper">
        <nav class="nav">
            <a href={base || "/"} class="logo">USER-AWARE AI</a>

            <div class="links">
                <a href="{base}/#overview" class="underline-animate">Overview</a
                >
                <a href="{base}/#data" class="underline-animate">Data</a>
                <a href="{base}/#annotation" class="underline-animate"
                    >Annotation</a
                >
                <a href="{base}/participate" class="underline-animate"
                    >Participate</a
                >
                <a href="{base}/#team" class="underline-animate">Team</a>
            </div>

            <a
                class="ghost-btn"
                href="mailto:dento019@umn.edu?subject=Contact%20Us"
            >
                Contact Us
            </a>
        </nav>
    </header>

    <section class="section">
        <div class="section-inner">
            <h1>Participate</h1>
            <p>
                Help us evaluate how well AI models understand real laboratory
                activity. If your lab is running physical experiments, we'd love
                to work with you.
            </p>

            <img
                src={`${base}/sciworkflow_recruit.png`}
                alt="If your lab is running physical experiments: participation steps and first steps if interested"
                style="display: block; width: 100%; max-width: 756px; height: auto; border-radius: 20px; margin: 24px auto 0;"
            />
        </div>
    </section>

    <section class="section section-bg">
        <div class="section-inner">
            <h3>Get Started</h3>

            <div class="cta-grid">
                <div class="side-card cta-card">
                    <h4>1. Book an Interview</h4>
                    <p>
                        Schedule a 30-minute orientation call to learn how the
                        study works and plan your recording sessions.
                    </p>
                    <a
                        href="https://calendar.app.google/DLCe9UhK2M2KVUnV9"
                        target="_blank"
                        rel="noopener noreferrer"
                    >
                        <button class="primary-btn">Book an Appointment</button>
                    </a>
                </div>

                <div class="side-card cta-card">
                    <h4>2. Sign Up</h4>
                    <p>
                        Fill out our short form to tell us about your lab and
                        research so we can get you started.
                    </p>
                    <a
                        href="https://forms.gle/d2waiu7vxqHgd55d6"
                        target="_blank"
                        rel="noopener noreferrer"
                    >
                        <button class="secondary-btn cta-btn"
                            >Fill Out the Form</button
                        >
                    </a>
                </div>
            </div>
        </div>
    </section>

    <section class="section">
        <div class="section-inner">
            <h3>FAQ</h3>

            <div class="faq-list">
                {#each faqs as item, i}
                    <div class="faq-item">
                        <button
                            class="faq-question"
                            onclick={() => toggle(i)}
                            aria-expanded={openIndex === i}
                        >
                            <span>{item.q}</span>
                            <span class="faq-icon"
                                >{openIndex === i ? "−" : "+"}</span
                            >
                        </button>

                        <div
                            class="faq-answer-wrapper"
                            class:open={openIndex === i}
                        >
                            <p class="faq-answer">{item.a}</p>
                        </div>
                    </div>
                {/each}
            </div>
        </div>
    </section>

    <footer>© 2026 Minnesota NLP Lab</footer>
</div>
