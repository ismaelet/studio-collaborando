<script lang="ts">
  import topDivider from "@images/landing/section-divider-pink.svg";
  import bottomDivider from "@images/landing/contact-divider.svg";
  import whatsapp from "@images/landing/social-whatsapp-outline.svg";
  import email from "@images/landing/contact-email.svg";
  import SectionHeading from "./SectionHeading.svelte";

  function sendEmail(event: SubmitEvent) {
    event.preventDefault();

    const form = event.currentTarget;
    if (!(form instanceof HTMLFormElement)) return;

    const fields = new FormData(form);
    const name = String(fields.get("name") ?? "");
    const address = String(fields.get("email") ?? "");
    const message = String(fields.get("message") ?? "");
    const subject = encodeURIComponent(`Contatto dal sito - ${name}`);
    const body = encodeURIComponent(`${message}\n\nDa: ${name} (${address})`);

    window.location.href = `mailto:email@domain.com?subject=${subject}&body=${body}`;
  }
</script>

<section class="contacts full-width" id="contatti" aria-labelledby="contacts-title">
  <img class="top-divider" src={topDivider} alt="" aria-hidden="true" />
  <div class="contacts-content">
    <SectionHeading
      eyebrow="Iniziamo da qui"
      title={"Prendersi cura di sé\nè già un primo passo"}
      id="contacts-title"
      showRule={false}
    />

    <div class="contacts-grid">
      <div class="contact-details">
        <h3>Contattaci</h3>
        <p>
          Lorem ipsum dolor sit amet consectetur adipiscing elit Ut et massa mi. Aliquam in
          hendrerit urna. Pellentesque sit amet sapien fringilla, mattis ligula consectetur,
          ultrices mauris. Maecenas vitae mattis tellus.
        </p>

        <div class="contact-links">
          <a class="contact-link" href="tel:+390000000000">
            <span class="contact-icon"><img src={whatsapp} alt="" /></span>
            <span>
              <strong>Whatsapp</strong>
              <span>+39 000 0000000</span>
            </span>
          </a>
          <a class="contact-link" href="mailto:email@domain.com">
            <span class="contact-icon"><img src={email} alt="" /></span>
            <span>
              <strong>E-mail</strong>
              <span>email@domain.com</span>
            </span>
          </a>
        </div>
      </div>

      <form class="contact-form" onsubmit={sendEmail}>
        <label>
          <span class="visually-hidden">Nome completo</span>
          <input name="name" autocomplete="name" placeholder="Nome completo" required />
        </label>
        <label>
          <span class="visually-hidden">E-mail</span>
          <input type="email" name="email" autocomplete="email" placeholder="E-mail" required />
        </label>
        <label class="message-field">
          <span class="visually-hidden">Testo</span>
          <textarea name="message" placeholder="Testo" required></textarea>
        </label>
        <button type="submit">Invia</button>
      </form>
    </div>
  </div>
  <img class="bottom-divider" src={bottomDivider} alt="" aria-hidden="true" />
</section>

<style>
  .contacts {
    position: relative;
    overflow: hidden;
    padding-top: 7.5rem;
    background: var(--color-secondary-100);
  }

  .top-divider,
  .bottom-divider {
    position: relative;
    left: 50%;
    display: block;
    width: 1920px;
    max-width: none;
    height: 120px;
    transform: translateX(-50%);
  }

  .top-divider {
    position: absolute;
    top: 0;
    transform: translateX(-50%) scaleY(-1);
  }

  .contacts-content {
    position: relative;
    width: min(100% - 2.5rem, 1200px);
    margin-inline: auto;
    padding-block: 4rem 6rem;
  }

  .contacts-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: clamp(3rem, 7vw, 6rem);
    margin-top: 5rem;
  }

  .contact-details {
    display: grid;
    align-content: start;
    gap: 2rem;
  }

  .contact-details h3 {
    margin: 0;
    color: var(--color-heading-400);
    font-family: var(--font-serif);
    font-size: 2.875rem;
    font-weight: 400;
  }

  .contact-details > p {
    margin: 0;
    color: var(--color-text-400);
    line-height: 1.65;
  }

  .contact-links {
    display: grid;
    gap: 1rem;
  }

  .contact-link {
    display: flex;
    align-items: center;
    gap: 1rem;
    color: inherit;
    text-decoration: none;
  }

  .contact-icon {
    display: grid;
    width: 48px;
    height: 48px;
    flex-shrink: 0;
    place-items: center;
    border-radius: 50%;
    background: var(--color-primary-400);
  }

  .contact-icon img {
    width: 20px;
    height: 20px;
    object-fit: contain;
  }

  .contact-link > span:last-child {
    display: grid;
    gap: 0.25rem;
  }

  .contact-link strong {
    color: var(--color-primary-500);
    font-family: var(--font-heading);
    font-size: 0.875rem;
    letter-spacing: 0.06em;
    text-transform: uppercase;
  }

  .contact-link > span:last-child > span {
    color: #9da2af;
    font-size: 0.875rem;
  }

  .contact-form {
    display: grid;
    align-content: space-between;
    gap: 1rem;
  }

  .contact-form label {
    display: block;
    border-bottom: 1px solid #ccc;
    padding-block: 0.75rem;
  }

  .contact-form input,
  .contact-form textarea {
    width: 100%;
    border: 0;
    outline: none;
    background: transparent;
    color: var(--color-heading-400);
    font: inherit;
  }

  .contact-form textarea {
    min-height: 130px;
    resize: vertical;
  }

  .contact-form input::placeholder,
  .contact-form textarea::placeholder {
    color: var(--color-text-400);
    opacity: 1;
  }

  .contact-form button {
    justify-self: end;
    min-width: 176px;
    border: 0;
    border-radius: 999px;
    padding: 1rem 2rem;
    background: var(--color-secondary-300);
    box-shadow: 0 24px 23px rgb(219 138 143 / 30%);
    color: white;
    cursor: pointer;
    font: inherit;
    transition: background-color 160ms ease;
  }

  .contact-form button:hover {
    background: var(--color-secondary-400);
  }

  .visually-hidden {
    position: absolute;
    overflow: hidden;
    width: 1px;
    height: 1px;
    clip: rect(0, 0, 0, 0);
    white-space: nowrap;
    clip-path: inset(50%);
  }

  @media (max-width: 760px) {
    .contacts {
      padding-top: 5rem;
    }

    .contacts-grid {
      grid-template-columns: 1fr;
      gap: 3rem;
      margin-top: 3rem;
    }

    .contact-details h3 {
      font-size: 2.25rem;
    }
  }
</style>
