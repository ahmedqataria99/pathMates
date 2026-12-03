<script setup>
import { computed, onMounted, onUnmounted, ref, watch } from 'vue'
import {
  ArrowDown, ArrowLeft, ArrowRight, AudioLines, BookOpenText, Check, ChevronDown,
  CircleHelp, Contrast, FileText, Globe2, Headphones, HeartHandshake, Home,
  Languages, MapPin, Menu, Mic, Minus, Plus, ScanLine, Settings2, ShoppingBasket,
  Sparkles, Sun, Volume2, X
} from 'lucide-vue-next'

const language = ref(localStorage.getItem('vela-language') || 'en')
const activePage = ref('home')
const isListening = ref(false)
const isHighContrast = ref(localStorage.getItem('vela-contrast') === 'true')
const fontScale = ref(Number(localStorage.getItem('vela-font-scale') || 1))
const speed = ref(1)
const notice = ref('')
const typedText = ref('')
const shoppingInput = ref('')
const shoppingItems = ref(JSON.parse(localStorage.getItem('vela-shopping') || '[]'))
const destination = ref('')
const currency = ref('USD')
const previewUrl = ref('')
const emergencyNumber = ref(localStorage.getItem('vela-emergency-number') || '')
const emergencyDraft = ref(emergencyNumber.value)
const emergencyModal = ref(false)
const mobileMenuOpen = ref(false)
let noticeTimer
let recognition

const copy = {
  en: {
    greeting: 'Your day, made easier.', dateLead: 'A little more independence, one step at a time.',
    home: 'Home', read: 'Read text', identify: 'Identify', money: 'Currency', shop: 'Shopping',
    navigate: 'Get around', emergency: 'Emergency', settings: 'Settings',
    speak: 'Speak to Vela', listenHint: 'Try “read this” or “help me get to the store”',
    quick: 'Your everyday tools', quickHint: 'Choose a tool, or ask Vela to open it.',
    readTitle: 'Read anything', readDesc: 'Listen to text you paste or type.',
    identifyTitle: 'What’s around me?', identifyDesc: 'Get help identifying objects and colors.',
    currencyTitle: 'Know your money', currencyDesc: 'Prepare a note or coin for recognition.',
    shopTitle: 'Shopping made simpler', shopDesc: 'Keep a list for your next trip.',
    moveTitle: 'Find your way', moveDesc: 'Plan a route to a destination.',
    emergencyTitle: 'Get help when you need it', emergencyDesc: 'Call a trusted contact from anywhere.',
    recent: 'Recently used', ready: 'Ready when you are', offline: 'Saved on this device',
    back: 'Back to home', startListening: 'Start voice command', stopListening: 'Stop listening',
    language: 'Language', english: 'English', arabic: 'العربية', contrast: 'High contrast',
    textSize: 'Text size', speech: 'Speech speed', increase: 'Increase text size', decrease: 'Decrease text size',
    enterText: 'Paste or type text to read aloud', readAloud: 'Read aloud', stop: 'Stop',
    uploadImage: 'Choose an image', uploadHint: 'Add a clear photo to inspect. Image analysis needs a vision service connection.',
    selectedImage: 'Image selected', visionPending: 'Image ready. Connect a vision model to describe it.',
    currencyPrompt: 'Choose the currency you are checking', currencyTip: 'For a reliable value, connect a local currency recognition model. Never rely on a camera estimate for a transaction.',
    addItem: 'Add to list', shoppingPlaceholder: 'Add an item to your list', emptyList: 'Your list is empty.',
    destinationPlaceholder: 'Where would you like to go?', planRoute: 'Open route in Maps',
    routeTip: 'Maps will provide directions. This app does not detect obstacles or replace a mobility aid.',
    setContact: 'Set trusted contact', callContact: 'Call trusted contact',
    emergencyNote: 'Choose someone you trust. This app does not contact emergency services automatically.',
    save: 'Save contact', cancel: 'Cancel', contactPlaceholder: 'Phone number, including country code',
    settingsTitle: 'Make Vela yours', settingsHint: 'Your accessibility preferences stay on this device.',
    status: 'All core controls are ready', voiceUnavailable: 'Voice recognition is not available in this browser. You can still use every control.',
    permission: 'Allow microphone access in your browser to use voice commands.',
    commandUnknown: 'I didn’t catch that. Try “open shopping” or “read text”.',
    welcome: 'Hello. What can I help you with today?', tapToListen: 'Listening. Say a command.',
    offlineLabel: 'Local data', features: 'TOOLS', support: 'SUPPORT',
    readTag: 'Browser speech', identifyTag: 'Vision service', currencyTag: 'Currency service',
    shoppingTag: 'Saved on device', navigationTag: 'Opens Maps', emergencyTag: 'Trusted contact',
    localDataNote: 'Shopping list and preferences', serviceSetup: 'Vision and currency tools need setup',
    readCommand: 'read', identifyCommand: 'identify', currencyCommand: 'currency',
    shopCommand: 'shopping', navigateCommand: 'navigate', emergencyCommand: 'emergency',
    more: 'More', clear: 'Remove', contactSaved: 'Trusted contact saved.',
    readReady: 'Text ready to read.', mapsEmpty: 'Enter a destination first.',
  },
  ar: {
    greeting: 'يومك أسهل مع ڤيلا.', dateLead: 'استقلالية أكبر، خطوة بخطوة.',
    home: 'الرئيسية', read: 'قراءة النصوص', identify: 'تعرّف على الأشياء', money: 'العملات', shop: 'التسوق',
    navigate: 'التنقل', emergency: 'الطوارئ', settings: 'الإعدادات',
    speak: 'تحدث إلى ڤيلا', listenHint: 'جرّب «اقرأ هذا» أو «ساعدني للوصول إلى المتجر»',
    quick: 'أدواتك اليومية', quickHint: 'اختر أداة أو اطلب من ڤيلا فتحها.',
    readTitle: 'اقرأ أي شيء', readDesc: 'استمع إلى نص تلصقه أو تكتبه.',
    identifyTitle: 'ماذا حولي؟', identifyDesc: 'تعرّف على الأشياء والألوان.',
    currencyTitle: 'تعرّف على نقودك', currencyDesc: 'جهّز ورقة نقدية أو عملة للتعرّف عليها.',
    shopTitle: 'تسوّق بسهولة', shopDesc: 'أنشئ قائمة لرحلتك القادمة.',
    moveTitle: 'اعثر على طريقك', moveDesc: 'خطط لمسار إلى وجهتك.',
    emergencyTitle: 'اطلب المساعدة عند الحاجة', emergencyDesc: 'اتصل بشخص تثق به من أي مكان.',
    recent: 'استخدمت مؤخراً', ready: 'جاهز عندما تكون مستعداً', offline: 'محفوظ على هذا الجهاز',
    back: 'العودة للرئيسية', startListening: 'بدء أمر صوتي', stopListening: 'إيقاف الاستماع',
    language: 'اللغة', english: 'English', arabic: 'العربية', contrast: 'تباين عالٍ',
    textSize: 'حجم النص', speech: 'سرعة النطق', increase: 'تكبير النص', decrease: 'تصغير النص',
    enterText: 'الصق أو اكتب نصاً لقراءته بصوت عالٍ', readAloud: 'اقرأ بصوت عالٍ', stop: 'إيقاف',
    uploadImage: 'اختر صورة', uploadHint: 'أضف صورة واضحة لفحصها. تحليل الصور يتطلب ربط خدمة رؤية.',
    selectedImage: 'تم اختيار الصورة', visionPending: 'الصورة جاهزة. اربط نموذج رؤية لوصفها.',
    currencyPrompt: 'اختر العملة التي تريد التحقق منها', currencyTip: 'للحصول على قيمة موثوقة، اربط نموذجاً محلياً للتعرف على العملات. لا تعتمد على تقدير الكاميرا في المعاملات.',
    addItem: 'أضف إلى القائمة', shoppingPlaceholder: 'أضف عنصراً إلى قائمتك', emptyList: 'قائمتك فارغة.',
    destinationPlaceholder: 'إلى أين تريد الذهاب؟', planRoute: 'افتح المسار في الخرائط',
    routeTip: 'ستقدم الخرائط التوجيهات. لا يكتشف هذا التطبيق العوائق ولا يغني عن وسائل التنقل المساعدة.',
    setContact: 'تعيين شخص موثوق', callContact: 'اتصل بالشخص الموثوق',
    emergencyNote: 'اختر شخصاً تثق به. لا يتصل هذا التطبيق بخدمات الطوارئ تلقائياً.',
    save: 'حفظ جهة الاتصال', cancel: 'إلغاء', contactPlaceholder: 'رقم الهاتف مع رمز الدولة',
    settingsTitle: 'خصص ڤيلا لك', settingsHint: 'تُحفظ إعدادات سهولة الوصول على هذا الجهاز.',
    status: 'جميع الأدوات جاهزة', voiceUnavailable: 'التعرف على الصوت غير متاح في هذا المتصفح. يمكنك استخدام جميع الأدوات.',
    permission: 'اسمح باستخدام الميكروفون من إعدادات المتصفح للأوامر الصوتية.',
    commandUnknown: 'لم أفهم ذلك. جرّب «افتح التسوق» أو «اقرأ النص».',
    welcome: 'مرحباً. كيف أساعدك اليوم؟', tapToListen: 'أستمع الآن. قل أمراً.',
    offlineLabel: 'بيانات محلية', features: 'الأدوات', support: 'المساعدة',
    readTag: 'نطق المتصفح', identifyTag: 'خدمة الرؤية', currencyTag: 'خدمة العملات',
    shoppingTag: 'محفوظ على الجهاز', navigationTag: 'يفتح الخرائط', emergencyTag: 'شخص موثوق',
    localDataNote: 'قائمة التسوق والإعدادات', serviceSetup: 'تحتاج أدوات الرؤية والعملات إلى إعداد',
    readCommand: 'قراءة', identifyCommand: 'تعرّف', currencyCommand: 'العملات',
    shopCommand: 'التسوق', navigateCommand: 'التنقل', emergencyCommand: 'الطوارئ',
    more: 'المزيد', clear: 'إزالة', contactSaved: 'تم حفظ جهة الاتصال الموثوقة.',
    readReady: 'النص جاهز للقراءة.', mapsEmpty: 'أدخل وجهة أولاً.',
  },
}
const t = computed(() => copy[language.value])
const isArabic = computed(() => language.value === 'ar')
const pageTitle = computed(() => t.value[activePage.value] || t.value.home)
const navItems = computed(() => [
  { id: 'home', label: t.value.home, icon: Home },
  { id: 'read', label: t.value.read, icon: BookOpenText },
  { id: 'identify', label: t.value.identify, icon: ScanLine },
  { id: 'money', label: t.value.money, icon: ScanLine },
  { id: 'shop', label: t.value.shop, icon: ShoppingBasket },
  { id: 'navigate', label: t.value.navigate, icon: MapPin },
  { id: 'emergency', label: t.value.emergency, icon: HeartHandshake },
])
const cards = computed(() => [
  { id: 'read', title: t.value.readTitle, desc: t.value.readDesc, icon: BookOpenText, color: 'coral', tag: t.value.readTag },
  { id: 'identify', title: t.value.identifyTitle, desc: t.value.identifyDesc, icon: ScanLine, color: 'green', tag: t.value.identifyTag },
  { id: 'money', title: t.value.currencyTitle, desc: t.value.currencyDesc, icon: Globe2, color: 'blue', tag: t.value.currencyTag },
  { id: 'shop', title: t.value.shopTitle, desc: t.value.shopDesc, icon: ShoppingBasket, color: 'yellow', tag: t.value.shoppingTag },
  { id: 'navigate', title: t.value.moveTitle, desc: t.value.moveDesc, icon: MapPin, color: 'green', tag: t.value.navigationTag },
  { id: 'emergency', title: t.value.emergencyTitle, desc: t.value.emergencyDesc, icon: HeartHandshake, color: 'coral', tag: t.value.emergencyTag },
])

function showNotice(message) {
  notice.value = message
  clearTimeout(noticeTimer)
  noticeTimer = setTimeout(() => { notice.value = '' }, 3800)
}
function go(page) {
  activePage.value = page
  mobileMenuOpen.value = false
  window.scrollTo({ top: 0, behavior: 'smooth' })
}
function openCommand(text) {
  const command = text.toLowerCase()
  const routes = [
    ['read', ['read', 'text', 'قراءة', 'اقرأ']],
    ['identify', ['identify', 'object', 'camera', 'لون', 'شيء', 'كاميرا']],
    ['money', ['currency', 'money', 'cash', 'نقود', 'عملة']],
    ['shop', ['shop', 'shopping', 'list', 'تسوق', 'قائمة']],
    ['navigate', ['navigate', 'direction', 'store', 'route', 'طريق', 'المتجر', 'وجهة']],
    ['emergency', ['emergency', 'help', 'خطر', 'طوارئ', 'مساعدة']],
    ['home', ['home', 'الرئيسية']],
  ]
  for (const [page, words] of routes) {
    if (words.some(word => command.includes(word))) {
      go(page)
      return
    }
  }
  showNotice(t.value.commandUnknown)
}
function toggleListening() {
  if (isListening.value) {
    recognition?.stop()
    isListening.value = false
    return
  }
  const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition
  if (!SpeechRecognition) {
    showNotice(t.value.voiceUnavailable)
    return
  }
  recognition = new SpeechRecognition()
  recognition.lang = isArabic.value ? 'ar' : 'en-US'
  recognition.interimResults = false
  recognition.onstart = () => { isListening.value = true; speak(t.value.tapToListen) }
  recognition.onresult = event => openCommand(event.results[0][0].transcript)
  recognition.onerror = event => showNotice(event.error === 'not-allowed' ? t.value.permission : t.value.commandUnknown)
  recognition.onend = () => { isListening.value = false }
  recognition.start()
}
function speak(text) {
  if (!('speechSynthesis' in window)) {
    showNotice(t.value.voiceUnavailable)
    return
  }
  window.speechSynthesis.cancel()
  const utterance = new SpeechSynthesisUtterance(text)
  utterance.lang = isArabic.value ? 'ar' : 'en-US'
  utterance.rate = speed.value
  window.speechSynthesis.speak(utterance)
}
function readText() {
  if (!typedText.value.trim()) {
    showNotice(t.value.readReady)
    return
  }
  speak(typedText.value)
}
function stopSpeech() {
  window.speechSynthesis?.cancel()
}
function chooseImage(event) {
  const file = event.target.files?.[0]
  if (!file) return
  if (previewUrl.value) URL.revokeObjectURL(previewUrl.value)
  previewUrl.value = URL.createObjectURL(file)
  showNotice(t.value.visionPending)
}
function addShoppingItem() {
  const value = shoppingInput.value.trim()
  if (!value) return
  shoppingItems.value.push({ id: crypto.randomUUID(), name: value, done: false })
  shoppingInput.value = ''
}
function removeShoppingItem(id) {
  shoppingItems.value = shoppingItems.value.filter(item => item.id !== id)
}
function saveContact() {
  const cleaned = emergencyDraft.value.trim()
  if (!/^\+?[\d\s().-]{5,20}$/.test(cleaned)) {
    showNotice(t.value.contactPlaceholder)
    return
  }
  emergencyNumber.value = cleaned
  emergencyModal.value = false
  showNotice(t.value.contactSaved)
}
function setContrast(value) {
  isHighContrast.value = value
}
function adjustFont(amount) {
  fontScale.value = Math.max(0.9, Math.min(1.3, Math.round((fontScale.value + amount) * 10) / 10))
}
function mapUrl() {
  if (!destination.value.trim()) {
    showNotice(t.value.mapsEmpty)
    return '#'
  }
  return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(destination.value.trim())}`
}
function openMap() {
  const url = mapUrl()
  if (url !== '#') window.open(url, '_blank', 'noopener,noreferrer')
}

watch(language, value => {
  localStorage.setItem('vela-language', value)
  document.documentElement.lang = value
  document.documentElement.dir = value === 'ar' ? 'rtl' : 'ltr'
})
watch(isHighContrast, value => {
  localStorage.setItem('vela-contrast', String(value))
  document.documentElement.classList.toggle('high-contrast', value)
})
watch(fontScale, value => {
  localStorage.setItem('vela-font-scale', String(value))
  document.documentElement.style.setProperty('--font-scale', value)
})
watch(shoppingItems, value => localStorage.setItem('vela-shopping', JSON.stringify(value)), { deep: true })
watch(emergencyNumber, value => localStorage.setItem('vela-emergency-number', value))
onMounted(() => {
  document.documentElement.lang = language.value
  document.documentElement.dir = isArabic.value ? 'rtl' : 'ltr'
  document.documentElement.classList.toggle('high-contrast', isHighContrast.value)
  document.documentElement.style.setProperty('--font-scale', fontScale.value)
})
onUnmounted(() => {
  window.speechSynthesis?.cancel()
  if (previewUrl.value) URL.revokeObjectURL(previewUrl.value)
})
</script>

<template>
  <div class="app-shell" :class="{ 'menu-open': mobileMenuOpen }">
    <a class="skip-link" href="#main">{{ isArabic ? 'تخط إلى المحتوى' : 'Skip to content' }}</a>
    <aside class="sidebar" :aria-label="isArabic ? 'التنقل الرئيسي' : 'Main navigation'">
      <a class="brand" href="#home" @click.prevent="go('home')" aria-label="Vela home">
        <span class="brand-mark"><AudioLines :size="23" stroke-width="2.5" /></span>
        <span class="brand-name">vela<span>.</span></span>
      </a>
      <div class="nav-group-label">{{ t.features }}</div>
      <nav class="primary-nav" aria-label="Primary">
        <button v-for="item in navItems.slice(0, 6)" :key="item.id" class="nav-item" :class="{ active: activePage === item.id }" @click="go(item.id)" :aria-current="activePage === item.id ? 'page' : undefined">
          <component :is="item.icon" :size="19" aria-hidden="true" /> <span>{{ item.label }}</span>
          <span v-if="item.id === 'shop'" class="nav-dot" :aria-label="t.shoppingTag"></span>
        </button>
      </nav>
      <div class="nav-group-label support-label">{{ t.support }}</div>
      <button class="nav-item" :class="{ active: activePage === 'emergency' }" @click="go('emergency')">
        <HeartHandshake :size="19" aria-hidden="true" /><span>{{ t.emergency }}</span>
      </button>
      <button class="nav-item" :class="{ active: activePage === 'settings' }" @click="go('settings')">
        <Settings2 :size="19" aria-hidden="true" /><span>{{ t.settings }}</span>
      </button>
      <div class="sidebar-bottom">
        <div class="offline-status"><span class="status-pulse"></span><span>{{ t.offlineLabel }}</span></div>
        <p>{{ t.localDataNote }}</p>
        <button class="profile-link" @click="go('settings')"><span class="profile-avatar">V</span><span><b>Vela</b><small>{{ t.settings }}</small></span><ChevronDown :size="16" /></button>
      </div>
    </aside>

    <div class="main-column">
      <header class="topbar">
        <button class="icon-button mobile-menu-button" @click="mobileMenuOpen = !mobileMenuOpen" :aria-label="mobileMenuOpen ? (isArabic ? 'إغلاق القائمة' : 'Close menu') : (isArabic ? 'فتح القائمة' : 'Open menu')">
          <X v-if="mobileMenuOpen" :size="21" /><Menu v-else :size="21" />
        </button>
        <div class="breadcrumb"><span>{{ t.home }}</span><ArrowRight :size="14" class="crumb-arrow" /><strong>{{ pageTitle }}</strong></div>
        <div class="top-actions">
          <button class="language-button" @click="language = isArabic ? 'en' : 'ar'" :aria-label="isArabic ? 'Switch to English' : 'التبديل إلى العربية'">
            <Languages :size="17" /><span>{{ isArabic ? 'English' : 'العربية' }}</span>
          </button>
          <button class="settings-shortcut" @click="go('settings')" :aria-label="t.settings"><Settings2 :size="19" /></button>
          <span class="top-avatar" aria-hidden="true">V</span>
        </div>
      </header>

      <main id="main" class="main-content" :aria-label="pageTitle">
        <template v-if="activePage === 'home'">
          <section class="welcome-row">
            <div class="welcome-copy">
              <p class="eyebrow"><Sun :size="15" /> {{ t.ready }}</p>
              <h1>{{ t.greeting }}</h1>
              <p class="welcome-subtitle">{{ t.dateLead }}</p>
            </div>
            <div class="welcome-art" aria-hidden="true">
              <div class="sun-disc"></div><div class="art-horizon"></div>
              <div class="art-lines"><span></span><span></span><span></span></div>
              <div class="art-caption">YOUR PACE. YOUR WAY.</div>
            </div>
          </section>

          <section class="voice-panel" aria-labelledby="voice-heading">
            <div class="voice-text">
              <div class="voice-kicker"><span class="live-dot"></span> {{ t.speak }}</div>
              <h2 id="voice-heading">{{ t.listenHint }}</h2>
            </div>
            <button class="voice-action" :class="{ listening: isListening }" @click="toggleListening" :aria-label="isListening ? t.stopListening : t.startListening" :aria-pressed="isListening">
              <span class="voice-rings"><Mic :size="25" /></span>
              <span>{{ isListening ? t.stopListening : t.speak }}</span>
            </button>
            <div class="voice-wave" aria-hidden="true"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div>
          </section>

          <section class="tools-section" aria-labelledby="tools-heading">
            <div class="section-heading"><div><p class="section-overline">{{ isArabic ? 'مصممة لحياتك اليومية' : 'MADE FOR YOUR EVERYDAY' }}</p><h2 id="tools-heading">{{ t.quick }}</h2></div><p>{{ t.quickHint }}</p></div>
            <div class="tool-grid">
              <button v-for="(card, index) in cards" :key="card.id" class="tool-card" :class="`tone-${card.color}`" @click="go(card.id)" :style="{ '--card-index': index }">
                <span class="tool-icon"><component :is="card.icon" :size="21" stroke-width="1.9" /></span>
                <span class="tool-card-copy"><strong>{{ card.title }}</strong><small>{{ card.desc }}</small></span>
                <span class="tool-tag"><span v-if="card.id === 'shop'" class="tiny-dot"></span>{{ card.tag }}</span>
                <ArrowRight class="tool-arrow" :size="17" />
              </button>
            </div>
          </section>

          <section class="bottom-row">
            <div class="offline-note"><span class="offline-icon"><Check :size="17" /></span><div><strong>{{ t.offlineLabel }}</strong><p>{{ t.localDataNote }}</p></div><span class="offline-tools">{{ t.serviceSetup }}</span></div>
            <button class="accessibility-link" @click="go('settings')"><Contrast :size="18" /><span>{{ t.settings }}</span><ArrowRight :size="16" /></button>
          </section>
        </template>

        <template v-else-if="activePage === 'read'">
          <section class="page-intro"><button class="back-link" @click="go('home')"><ArrowLeft :size="16" />{{ t.back }}</button><span class="intro-icon tone-coral"><BookOpenText :size="22" /></span><p class="section-overline">{{ t.offlineLabel }}</p><h1>{{ t.readTitle }}</h1><p>{{ t.readDesc }}</p></section>
          <section class="work-area read-work"><label class="field-label" for="read-text">{{ t.enterText }}</label><textarea id="read-text" v-model="typedText" rows="9" :placeholder="t.enterText"></textarea><div class="work-controls"><label class="speed-control"><Volume2 :size="18" /><span>{{ t.speech }}</span><input v-model.number="speed" type="range" min="0.7" max="1.4" step="0.1" :aria-label="t.speech" /><output>{{ speed.toFixed(1) }}×</output></label><div class="button-row"><button class="primary-button" @click="readText"><Volume2 :size="18" />{{ t.readAloud }}</button><button class="secondary-button" @click="stopSpeech">{{ t.stop }}</button></div></div></section>
        </template>

        <template v-else-if="activePage === 'identify'">
          <section class="page-intro"><button class="back-link" @click="go('home')"><ArrowLeft :size="16" />{{ t.back }}</button><span class="intro-icon tone-green"><ScanLine :size="22" /></span><p class="section-overline">{{ t.identifyTag }}</p><h1>{{ t.identifyTitle }}</h1><p>{{ t.identifyDesc }}</p></section>
          <section class="work-area upload-work"><label class="upload-box" for="image-input"><span class="upload-symbol"><ScanLine :size="28" /></span><strong>{{ previewUrl ? t.selectedImage : t.uploadImage }}</strong><span>{{ t.uploadHint }}</span><input id="image-input" type="file" accept="image/*" capture="environment" @change="chooseImage" /></label><div v-if="previewUrl" class="image-preview"><img :src="previewUrl" alt="Selected image for object identification" /><p>{{ t.visionPending }}</p></div><div class="safety-note"><CircleHelp :size="18" /><span>{{ t.uploadHint }}</span></div></section>
        </template>

        <template v-else-if="activePage === 'money'">
          <section class="page-intro"><button class="back-link" @click="go('home')"><ArrowLeft :size="16" />{{ t.back }}</button><span class="intro-icon tone-blue"><Globe2 :size="22" /></span><p class="section-overline">{{ t.currencyTag }}</p><h1>{{ t.currencyTitle }}</h1><p>{{ t.currencyDesc }}</p></section>
          <section class="work-area money-work"><label class="field-label" for="currency-select">{{ t.currencyPrompt }}</label><select id="currency-select" v-model="currency"><option value="USD">US Dollar (USD)</option><option value="EUR">Euro (EUR)</option><option value="GBP">British Pound (GBP)</option><option value="EGP">Egyptian Pound (EGP)</option><option value="SAR">Saudi Riyal (SAR)</option><option value="AED">UAE Dirham (AED)</option></select><label class="upload-box currency-upload" for="currency-image"><span class="money-illustration"><span>{{ currency }}</span><i></i></span><strong>{{ t.uploadImage }}</strong><span>{{ t.uploadHint }}</span><input id="currency-image" type="file" accept="image/*" capture="environment" @change="chooseImage" /></label><div class="safety-note"><CircleHelp :size="18" /><span>{{ t.currencyTip }}</span></div></section>
        </template>

        <template v-else-if="activePage === 'shop'">
          <section class="page-intro"><button class="back-link" @click="go('home')"><ArrowLeft :size="16" />{{ t.back }}</button><span class="intro-icon tone-yellow"><ShoppingBasket :size="22" /></span><p class="section-overline">{{ t.more }}</p><h1>{{ t.shopTitle }}</h1><p>{{ t.shopDesc }}</p></section>
          <section class="work-area list-work"><form class="add-item-form" @submit.prevent="addShoppingItem"><input v-model="shoppingInput" :placeholder="t.shoppingPlaceholder" :aria-label="t.shoppingPlaceholder" /><button class="primary-button" type="submit"><Plus :size="18" />{{ t.addItem }}</button></form><ul v-if="shoppingItems.length" class="shopping-list"><li v-for="item in shoppingItems" :key="item.id"><label><input v-model="item.done" type="checkbox" /><span :class="{ completed: item.done }">{{ item.name }}</span></label><button class="icon-button remove-item" @click="removeShoppingItem(item.id)" :aria-label="`${t.clear}: ${item.name}`"><X :size="17" /></button></li></ul><p v-else class="empty-state"><ShoppingBasket :size="24" />{{ t.emptyList }}</p><div class="safety-note"><CircleHelp :size="18" /><span>{{ t.uploadHint }}</span></div></section>
        </template>

        <template v-else-if="activePage === 'navigate'">
          <section class="page-intro"><button class="back-link" @click="go('home')"><ArrowLeft :size="16" />{{ t.back }}</button><span class="intro-icon tone-green"><MapPin :size="22" /></span><p class="section-overline">{{ t.more }}</p><h1>{{ t.moveTitle }}</h1><p>{{ t.moveDesc }}</p></section>
          <section class="work-area route-work"><label class="field-label" for="destination">{{ t.destinationPlaceholder }}</label><form class="add-item-form" @submit.prevent="openMap"><input id="destination" v-model="destination" :placeholder="t.destinationPlaceholder" /><button class="primary-button" type="submit"><MapPin :size="18" />{{ t.planRoute }}</button></form><div class="route-preview"><div class="route-path"><span class="route-start"></span><span class="route-line"></span><span class="route-end"></span></div><div><strong>{{ destination || t.navigate }}</strong><p>{{ t.routeTip }}</p></div></div><div class="safety-note"><CircleHelp :size="18" /><span>{{ t.routeTip }}</span></div></section>
        </template>

        <template v-else-if="activePage === 'emergency'">
          <section class="page-intro"><button class="back-link" @click="go('home')"><ArrowLeft :size="16" />{{ t.back }}</button><span class="intro-icon tone-coral"><HeartHandshake :size="22" /></span><p class="section-overline">{{ t.support }}</p><h1>{{ t.emergencyTitle }}</h1><p>{{ t.emergencyDesc }}</p></section>
          <section class="work-area emergency-work"><div class="emergency-symbol"><HeartHandshake :size="32" /></div><h2>{{ t.emergency }}</h2><p>{{ t.emergencyNote }}</p><a v-if="emergencyNumber" class="primary-button call-button" :href="`tel:${emergencyNumber.replace(/[^+\d]/g, '')}`"><Mic :size="18" />{{ t.callContact }}</a><button class="secondary-button" @click="emergencyDraft = emergencyNumber; emergencyModal = true">{{ t.setContact }}</button><div class="safety-note"><CircleHelp :size="18" /><span>{{ t.emergencyNote }}</span></div></section>
        </template>

        <template v-else>
          <section class="page-intro"><button class="back-link" @click="go('home')"><ArrowLeft :size="16" />{{ t.back }}</button><span class="intro-icon tone-blue"><Settings2 :size="22" /></span><p class="section-overline">{{ t.support }}</p><h1>{{ t.settingsTitle }}</h1><p>{{ t.settingsHint }}</p></section>
          <section class="work-area settings-work"><div class="setting-row"><div><strong>{{ t.language }}</strong><small>{{ t.english }} / {{ t.arabic }}</small></div><button class="secondary-button" @click="language = isArabic ? 'en' : 'ar'"><Languages :size="17" />{{ isArabic ? t.english : t.arabic }}</button></div><div class="setting-row"><div><strong>{{ t.contrast }}</strong><small>{{ t.settingsHint }}</small></div><button class="toggle-switch" role="switch" :aria-checked="isHighContrast" :aria-label="t.contrast" @click="setContrast(!isHighContrast)"><span></span></button></div><div class="setting-row"><div><strong>{{ t.textSize }}</strong><small>{{ Math.round(fontScale * 100) }}%</small></div><div class="stepper"><button class="icon-button" @click="adjustFont(-0.1)" :aria-label="t.decrease"><Minus :size="17" /></button><button class="icon-button" @click="adjustFont(0.1)" :aria-label="t.increase"><Plus :size="17" /></button></div></div><div class="setting-row"><div><strong>{{ t.speech }}</strong><small>{{ speed.toFixed(1) }}×</small></div><input v-model.number="speed" type="range" min="0.7" max="1.4" step="0.1" :aria-label="t.speech" /></div><div class="setting-row"><div><strong>{{ t.emergency }}</strong><small>{{ emergencyNumber || t.emergencyNote }}</small></div><button class="secondary-button" @click="emergencyDraft = emergencyNumber; emergencyModal = true">{{ t.setContact }}</button></div></section>
        </template>
      </main>
    </div>

    <div v-if="mobileMenuOpen" class="mobile-scrim" @click="mobileMenuOpen = false"></div>
    <div v-if="notice" class="live-announcement" role="status" aria-live="polite">{{ notice }}</div>
    <div v-if="emergencyModal" class="modal-backdrop" @click.self="emergencyModal = false"><section class="modal" role="dialog" aria-modal="true" :aria-labelledby="'contact-heading'"><button class="modal-close icon-button" @click="emergencyModal = false" :aria-label="t.cancel"><X :size="20" /></button><HeartHandshake class="modal-icon" :size="25" /><h2 id="contact-heading">{{ t.setContact }}</h2><p>{{ t.emergencyNote }}</p><label class="field-label" for="emergency-number">{{ t.contactPlaceholder }}</label><input id="emergency-number" v-model="emergencyDraft" type="tel" autocomplete="tel" :placeholder="t.contactPlaceholder" /><div class="modal-actions"><button class="secondary-button" @click="emergencyModal = false">{{ t.cancel }}</button><button class="primary-button" @click="saveContact"><Check :size="17" />{{ t.save }}</button></div></section></div>
  </div>
</template>