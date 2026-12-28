# FreeSpaceTerminalMonitor 🚀

Uno script Bash per monitorare lo spazio su disco in macOS, con output colorato e soglie personalizzabili.  
**Perfetto per sysadmin, sviluppatori o chiunque voglia tenere d'occhio lo storage!**

---

## 📌 Funzionalità
✅ Mostra **spazio totale e libero** (in GB decimali) per tutti i volumi montati in `/Volumes`  
✅ Esclude i volumi `ProNTFSDrive` e `XX - Data`  
✅ **Colori intuitivi**:  
   - 🔴 **Rosso** se lo spazio libero è sotto il 15% (soglia personalizzabile via `free_threshold_percentage`)  
   - 🟢 **Verde** se lo spazio è sufficiente  
✅ Calcola automaticamente la **percentuale di spazio libero** e la soglia minima in GB  
✅ Icona di avviso (⚠️) per volumi critici  

> **Nota sulla misura**: lo spazio libero è letto da `df` (colonna *Available*), cioè lo
> spazio **immediatamente utilizzabile**. È una stima più prudente di quella del Finder,
> che somma anche lo spazio *purgeable* e quello recuperabile dal contenitore APFS
> (snapshot, cache). La differenza tra `df` e il Finder è quindi normale e attesa.

---
