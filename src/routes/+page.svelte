<script lang="ts">
  import { onMount } from "svelte";
  import { invoke } from "@tauri-apps/api/core";
  import { db } from "../firebase";
  import { collection, onSnapshot, query, addDoc, deleteDoc, updateDoc, doc, serverTimestamp, orderBy, Timestamp } from "firebase/firestore";
  import { isPermissionGranted, requestPermission, sendNotification } from '@tauri-apps/plugin-notification';

  interface Note {
    id: string;
    content: string;
    createdAt: any;
    reminderAt?: Timestamp;
    completed?: boolean;
  }

  let notes = $state<Note[]>([]);
  let newNote = $state("");
  let alwaysOnTop = $state(true);
  let schedulingId = $state<string | null>(null);
  let editingId = $state<string | null>(null);
  let editedContent = $state("");
  let selectedDateTime = $state("");
  let notifiedIds = new Set<string>();

  onMount(() => {
    if (!db) return;
    const q = query(collection(db, "notes"), orderBy("createdAt", "desc"));
    const unsubscribe = onSnapshot(q, (snapshot) => {
      notes = snapshot.docs.map(doc => ({
        id: doc.id,
        ...doc.data()
      })) as Note[];
    }, (error) => {
      console.error("Firestore error:", error);
    });

    setupNotifications();

    // High-precision check every second
    const interval = setInterval(checkReminders, 1000);

    return () => {
      unsubscribe();
      clearInterval(interval);
    };
  });

  async function setupNotifications() {
    let permission = await isPermissionGranted();
    if (!permission) {
      await requestPermission();
    }
  }

  function checkReminders() {
    const now = new Date();
    
    notes.forEach(note => {
      if (note.reminderAt && !notifiedIds.has(note.id)) {
        const reminderDate = note.reminderAt.toDate();
        const diffMs = now.getTime() - reminderDate.getTime();

        // Trigger if we are at or past the time (within a 5 second window)
        if (diffMs >= 0 && diffMs < 5000) {
          notifiedIds.add(note.id); // Local lock to prevent double triggering
          triggerNotification(note);
        }
      }
    });
  }

  async function triggerNotification(note: Note) {
    try {
      if (await isPermissionGranted()) {
        sendNotification({ 
          title: 'Sticky Note Reminder!', 
          body: note.content.substring(0, 100)
        });
        
        // Send Telegram Notification
        await sendTelegramMessage(note.content);

        // Clear from DB
        await handleScheduleNote(note.id, null);
        // Remove from local lock after a delay to ensure DB sync happened
        setTimeout(() => notifiedIds.delete(note.id), 10000);
      }
    } catch (err) {
      console.error("[Notifications] Error:", err);
      notifiedIds.delete(note.id); // Release lock on error
    }
  }

  async function sendTelegramMessage(text: string) {
    const token = import.meta.env.VITE_TELEGRAM_BOT_TOKEN;
    const chatId = import.meta.env.VITE_TELEGRAM_CHAT_ID;

    if (!token || !chatId) {
      console.warn("[Telegram] Credentials missing in .env");
      return;
    }

    try {
      const response = await fetch(`https://api.telegram.org/bot${token}/sendMessage`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          chat_id: chatId,
          text: `🔔 *Sticky Note Reminder!*\n\n${text}`,
          parse_mode: 'Markdown'
        })
      });

      if (!response.ok) {
        const errorData = await response.json();
        console.error("[Telegram] Error response:", errorData);
      } else {
        console.log("[Telegram] Message sent successfully");
      }
    } catch (err) {
      console.error("[Telegram] Fetch failed:", err);
    }
  }

  async function testNotification() {
    console.log("[Notifications] Manually testing...");
    if (await isPermissionGranted()) {
      sendNotification({ title: 'Test', body: 'This is a test notification!' });
    } else {
      setupNotifications();
    }
  }

  async function handleAddNote() {
    if (!newNote.trim() || !db) return;
    try {
      await addDoc(collection(db, "notes"), {
        content: newNote,
        createdAt: serverTimestamp(),
        completed: false
      });
      newNote = "";
      
      if (await isPermissionGranted()) {
        sendNotification({ title: 'Sticky Note', body: 'New note added!' });
      }
    } catch (e) {
      console.error("Error adding note:", e);
    }
  }

  async function handleDeleteNote(id: string) {
    if (!db) return;
    try {
      await deleteDoc(doc(db, "notes", id));
    } catch (e) {
      console.error("Error deleting note:", e);
    }
  }

  async function handleUpdateNote(id: string) {
    if (!db || !editedContent.trim()) return;
    try {
      await updateDoc(doc(db, "notes", id), {
        content: editedContent
      });
      editingId = null;
      editedContent = "";
    } catch (e) {
      console.error("Error updating note:", e);
    }
  }

  async function handleToggleComplete(id: string, currentStatus: boolean) {
    if (!db) return;
    try {
      await updateDoc(doc(db, "notes", id), {
        completed: !currentStatus
      });
    } catch (e) {
      console.error("Error toggling note status:", e);
    }
  }

  async function handleScheduleNote(id: string, dateTime: string | null) {
    if (!db) return;
    try {
      const reminderAt = dateTime ? Timestamp.fromDate(new Date(dateTime)) : null;
      await updateDoc(doc(db, "notes", id), { reminderAt });
      schedulingId = null;
      selectedDateTime = "";
    } catch (e) {
      console.error("Error scheduling note:", e);
    }
  }

  async function toggleAlwaysOnTop(e: MouseEvent) {
    e.stopPropagation();
    try {
      alwaysOnTop = !alwaysOnTop;
      console.log("%c [JS] Toggling alwaysOnTop to:", "color: #00ff00; font-weight: bold", alwaysOnTop);
      // Change key back to camelCase as requested by the error message
      await invoke("set_always_on_top", { alwaysOnTop: alwaysOnTop });
      console.log("%c [JS] Invoke successful", "color: #00ff00");
    } catch (err) {
      console.error("%c [JS] Invoke failed:", "color: #ff0000", err);
    }
  }

  async function quitApp() {
    await invoke("quit_app");
  }

  function handleKeydown(e: KeyboardEvent) {
    if (e.key === 'Enter' || e.key === ' ') {
      startDrag();
    }
  }

  function startDrag() {
    console.log("[JS] Starting drag...");
    invoke("start_dragging");
  }

  function focusAction(node: HTMLInputElement) {
    node.focus();
  }
</script>

<div class="h-screen w-screen flex flex-col p-4 overflow-hidden select-none">
  <!-- Draggable Handle -->
  <div 
    onmousedown={startDrag}
    onkeydown={handleKeydown}
    role="button"
    tabindex="0"
    aria-label="Drag Window"
    class="h-10 w-full flex items-center justify-between px-3 cursor-move bg-white/70 backdrop-blur-xl rounded-t-2xl border-t border-x border-white/40 shadow-lg"
  >
    <span class="text-xs font-bold text-black/60 uppercase tracking-widest pointer-events-none">Sticky Notes</span>
    <button 
      onclick={toggleAlwaysOnTop}
      onmousedown={(e) => e.stopPropagation()}
      class="text-[10px] px-2 py-1 rounded bg-black/5 hover:bg-black/10 text-black/80 border border-black/10 transition-all font-medium"
    >
      {alwaysOnTop ? "Pinned" : "Pin"}
    </button>
  </div>

  <!-- Content Area -->
  <div class="flex-1 bg-white/60 backdrop-blur-2xl border-x border-b border-white/40 rounded-b-2xl overflow-hidden flex flex-col shadow-2xl">
    <!-- Input -->
    <div class="p-4 border-b border-white/20">
      <div class="flex gap-2">
        <input 
          bind:value={newNote}
          placeholder="Type a note..."
          class="flex-1 bg-white/20 border border-white/30 rounded-lg px-3 py-2 text-sm text-black placeholder:text-black/40 focus:outline-none focus:bg-white/40 transition-all shadow-inner"
          onkeydown={(e) => e.key === 'Enter' && handleAddNote()}
        />
        <button 
          onclick={handleAddNote}
          class="bg-black/10 hover:bg-black/20 text-black px-4 py-2 rounded-lg text-sm transition-all border border-black/10 font-bold"
        >
          +
        </button>
      </div>
    </div>

    <!-- Notes List -->
    <div class="flex-1 overflow-y-auto p-4 custom-scrollbar">
      {#if notes.length === 0}
        <div class="h-full flex items-center justify-center text-black/30 text-xs font-medium italic">
          No notes yet...
        </div>
      {:else}
        {#each notes as note (note.id)}
          <div class="mb-3 p-4 bg-white/40 border border-white/20 rounded-xl group hover:bg-white/60 transition-all shadow-sm relative {note.completed ? 'opacity-75' : ''}">
            <div class="absolute top-2 right-2 flex flex-col items-end gap-1 transition-all">
              <!-- Top Row: Tick -->
              <button 
                onclick={() => handleToggleComplete(note.id, note.completed || false)}
                class="p-1.5 {note.completed ? 'text-green-600 bg-green-500/10 opacity-100' : 'text-gray-400 opacity-0 group-hover:opacity-100'} hover:bg-green-500/20 rounded-lg transition-all"
                aria-label="Toggle complete"
              >
                <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"/></svg>
              </button>
              
              <!-- Bottom Row: Schedule and Delete -->
              <div class="flex gap-1 opacity-0 group-hover:opacity-100 transition-all">
                <button 
                  onclick={() => { schedulingId = schedulingId === note.id ? null : note.id; selectedDateTime = ""; }}
                  class="p-1.5 hover:bg-blue-500/20 text-blue-600 rounded-lg transition-all"
                  aria-label="Schedule reminder"
                >
                  <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>
                </button>
                <button 
                  onclick={() => handleDeleteNote(note.id)}
                  class="p-1.5 hover:bg-red-500/20 text-red-600 rounded-lg transition-all"
                  aria-label="Delete note"
                >
                  <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M3 6h18"/><path d="M19 6v14c0 1-1 2-2 2H7c-1 0-2-1-2-2V6"/><path d="M8 6V4c0-1 1-2 2-2h4c1 0 2 1 2 2v2"/><line x1="10" x2="10" y1="11" y2="17"/><line x1="14" x2="14" y1="11" y2="17"/></svg>
                </button>
              </div>
            </div>

            <div class="pr-16">
              {#if editingId === note.id}
                <input 
                  bind:value={editedContent}
                  use:focusAction
                  class="w-full bg-transparent border-b border-black/20 text-sm {note.completed ? 'text-black/40 italic' : 'text-black/80'} font-medium focus:outline-none focus:border-black/40 transition-all py-0"
                  onkeydown={(e) => {
                    if (e.key === 'Enter') {
                      handleUpdateNote(note.id);
                    }
                    if (e.key === 'Escape') {
                      editingId = null;
                    }
                  }}
                  onblur={() => {
                    if (editingId === note.id) handleUpdateNote(note.id);
                  }}
                />
              {:else}
                <div class="relative">
                  <p class="inline text-sm {note.completed ? 'text-black/40 line-through italic' : 'text-black/80'} leading-relaxed font-medium whitespace-pre-wrap">
                    {note.content}
                    <button 
                      onclick={() => { editingId = note.id; editedContent = note.content; }}
                      class="inline-flex items-center align-middle ml-1.5 p-0.5 opacity-0 group-hover:opacity-100 text-black/30 hover:text-black/60 transition-all translate-y-[-1px]"
                      aria-label="Edit note"
                    >
                      <svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M17 3a2.828 2.828 0 1 1 4 4L7.5 20.5 2 22l1.5-5.5L17 3z"/></svg>
                    </button>
                  </p>
                </div>
              {/if}
            </div>
            
            {#if schedulingId === note.id}
              <div class="mt-3 p-2 bg-white/50 rounded-lg border border-blue-200">
                <input 
                  type="datetime-local" 
                  bind:value={selectedDateTime}
                  class="w-full text-xs p-1 bg-white border border-blue-300 rounded focus:outline-none"
                />
                <div class="flex justify-end gap-2 mt-2">
                  <button 
                    onclick={() => schedulingId = null}
                    class="text-[10px] text-gray-500 hover:text-gray-700 font-bold"
                  >Cancel</button>
                  <button 
                    onclick={() => handleScheduleNote(note.id, selectedDateTime)}
                    class="text-[10px] bg-blue-500 text-white px-2 py-1 rounded hover:bg-blue-600 transition-colors font-bold"
                  >Save</button>
                </div>
              </div>
            {/if}


            <div class="mt-2 text-[10px] text-black/40 flex justify-between font-bold items-center">
              <span>{note.createdAt?.toDate().toLocaleTimeString() || 'Just now'}</span>
              {#if note.reminderAt}
                <span class="flex items-center gap-1 text-blue-600 bg-blue-50/50 px-1.5 py-0.5 rounded-full border border-blue-100">
                  <svg xmlns="http://www.w3.org/2000/svg" width="10" height="10" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><path d="M18 8A6 6 0 0 0 6 8c0 7-3 9-3 9h18s-3-2-3-9"/><path d="M13.73 21a2 2 0 0 1-3.46 0"/></svg>
                  {note.reminderAt.toDate().toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'})}
                </span>
              {/if}
            </div>
          </div>
        {/each}
      {/if}
    </div>
  </div>
</div>

<style>
  :global(body) {
    background: transparent !important;
  }
  
  .custom-scrollbar::-webkit-scrollbar {
    width: 4px;
  }
  .custom-scrollbar::-webkit-scrollbar-track {
    background: transparent;
  }
  .custom-scrollbar::-webkit-scrollbar-thumb {
    background: rgba(0, 0, 0, 0.1);
    border-radius: 10px;
  }
  .custom-scrollbar::-webkit-scrollbar-thumb:hover {
    background: rgba(0, 0, 0, 0.2);
  }
</style>
