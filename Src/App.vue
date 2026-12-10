<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import {
  createUserWithEmailAndPassword,
  signInWithEmailAndPassword,
  signOut,
  onAuthStateChanged
} from 'firebase/auth'

import {
  collection,
  doc,
  setDoc,
  getDocs,
  addDoc,
  query,
  orderBy,
  onSnapshot,
  serverTimestamp
} from 'firebase/firestore'

import { auth, db } from './firebase'

const email = ref('')
const password = ref('')
const name = ref('')
const user = ref(null)
const people = ref([])
const selected = ref(null)
const messages = ref([])
const message = ref('')
const error = ref('')
const loading = ref(false)

let stopAuth = null
let stopMessages = null

onMounted(() => {
  stopAuth = onAuthStateChanged(auth, async currentUser => {
    user.value = currentUser

    if (currentUser) {
      await loadPeople()
    }
  })
})

onUnmounted(() => {
  if (stopAuth) stopAuth()
  if (stopMessages) stopMessages()
})

async function register() {
  error.value = ''
  loading.value = true

  try {
    const result = await createUserWithEmailAndPassword(
      auth,
      email.value,
      password.value
    )

    await setDoc(doc(db, 'users', result.user.uid), {
      name: name.value,
      email: email.value,
      uid: result.user.uid
    })

    await loadPeople()
  } catch (e) {
    error.value = e.message
  }

  loading.value = false
}

async function login() {
  error.value = ''
  loading.value = true

  try {
    await signInWithEmailAndPassword(
      auth,
      email.value,
      password.value
    )
  } catch (e) {
    error.value = e.message
  }

  loading.value = false
}

async function loadPeople() {
  try {
    const result = await getDocs(collection(db, 'users'))

    people.value = result.docs
      .map(item => item.data())
      .filter(person => person.uid !== user.value.uid)
  } catch (e) {
    error.value = e.message
  }
}

function openChat(person) {
  selected.value = person
  messages.value = []

  if (stopMessages) stopMessages()

  const ids = [user.value.uid, person.uid].sort()
  const chatId = ids.join('_')

  const messagesQuery = query(
    collection(db, 'chats', chatId, 'messages'),
    orderBy('createdAt')
  )

  stopMessages = onSnapshot(messagesQuery, snapshot => {
    messages.value = snapshot.docs.map(item => ({
      id: item.id,
      ...item.data()
    }))
  }, e => {
    error.value = e.message
  })
}

async function sendMessage() {
  if (!message.value.trim() || !selected.value) return

  const text = message.value.trim()
  message.value = ''

  const ids = [user.value.uid, selected.value.uid].sort()
  const chatId = ids.join('_')

  try {
    await addDoc(
      collection(db, 'chats', chatId, 'messages'),
      {
        text,
        sender: user.value.uid,
        senderName: user.value.displayName || user.value.email,
        createdAt: serverTimestamp()
      }
    )
  } catch (e) {
    error.value = e.message
    message.value = text
  }
}
