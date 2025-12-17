import tkinter as tk
from tkinter import ttk, messagebox
import sqlite3
from datetime import datetime, timedelta

DB_FILE = "tasks.db"

def validar_fecha(f): 
    try: datetime.strptime(f, "%Y-%m-%d"); return True
    except: return False

class TaskDB:
    def __init__(self, path=DB_FILE):
        self.conn = sqlite3.connect(path)
        self.conn.execute("""CREATE TABLE IF NOT EXISTS tasks(
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            title TEXT NOT NULL, description TEXT, due_date TEXT,
            priority TEXT, status TEXT, created_at TEXT)""")
        self.conn.commit()
    def add_task(self, t,d,desc,pr,st): self.conn.execute("INSERT INTO tasks(title,description,due_date,priority,status,created_at) VALUES(?,?,?,?,?,?)",(t,d,desc,pr,st,datetime.now().isoformat())); self.conn.commit()
    def update_task(self,id,t,d,du,pr,st): self.conn.execute("UPDATE tasks SET title=?,description=?,due_date=?,priority=?,status=? WHERE id=?",(t,d,du,pr,st,id)); self.conn.commit()
    def delete_task(self,id): self.conn.execute("DELETE FROM tasks WHERE id=?",(id,)); self.conn.commit()
    def get_all_tasks(self): return self.conn.execute("SELECT id,title,description,created_at,due_date,priority,status FROM tasks ORDER BY id DESC").fetchall()
    def get_task(self,id): return self.conn.execute("SELECT id,title,description,created_at,due_date,priority,status FROM tasks WHERE id=?",(id,)).fetchone()
    def search_tasks(self,q): q=f"%{q}%"; return self.conn.execute("SELECT id,title,description,created_at,due_date,priority,status FROM tasks WHERE title LIKE ? OR description LIKE ? ORDER BY id DESC",(q,q)).fetchall()
    def close(self): self.conn.close()

class TaskForm(tk.Toplevel):
    def __init__(self,m,db,on_save,tid=None):
        super().__init__(m)
        self.db,self.on_save,self.task_id=db,on_save,tid
        self.title("Agregar Tarea" if not tid else "Editar Tarea"); self.resizable(False,False)
        pad=8; self.columnconfigure(1,weight=1)
        labels=["Título:*","Descripción:","Fecha vencimiento (YYYY-MM-DD):","Prioridad:","Estado:"]
        for i,l in enumerate(labels):
            ttk.Label(self,text=l).grid(row=i,column=0,padx=pad,pady=pad,sticky="e" if i!=1 else "ne")
        self.title_var=tk.StringVar(); ttk.Entry(self,textvariable=self.title_var,width=50).grid(row=0,column=1,padx=pad,pady=pad)
        self.desc_text=tk.Text(self,height=5,width=50); self.desc_text.grid(row=1,column=1,padx=pad,pady=pad)
        self.due_var=tk.StringVar(); ttk.Entry(self,textvariable=self.due_var).grid(row=2,column=1,padx=pad,pady=pad,sticky="we")
        self.priority_var=tk.StringVar(); cb1=ttk.Combobox(self,textvariable=self.priority_var,values=["Baja","Media","Alta"],state="readonly"); cb1.grid(row=3,column=1,padx=pad,pady=pad); cb1.current(1)
        self.status_var=tk.StringVar(); cb2=ttk.Combobox(self,textvariable=self.status_var,values=["Pendiente","En progreso","Completada"],state="readonly"); cb2.grid(row=4,column=1,padx=pad,pady=pad); cb2.current(0)
        self.created_label=ttk.Label(self,text=""); self.created_label.grid(row=5,column=1,padx=pad,pady=(4,0),sticky="w")
        frm=ttk.Frame(self); frm.grid(row=6,column=0,columnspan=2,pady=(6,pad))
        ttk.Button(frm,text="Guardar",command=self.guardar).pack(side="left",padx=5); ttk.Button(frm,text="Cancelar",command=self.destroy).pack(side="left")
        if tid: self.load_task()
    def load_task(self):
        r=self.db.get_task(self.task_id)
        if r: tid,title,desc,created,due,pr,st=r; self.title_var.set(title); self.desc_text.delete("1.0",tk.END); self.desc_text.insert("1.0",desc or ""); self.due_var.set(due or ""); pr and self.priority_var.set(pr); st and self.status_var.set(st); self.created_label.config(text=f"Fecha creación: {datetime.fromisoformat(created).strftime('%Y-%m-%d %H:%M')}" if created else "")
    def guardar(self):
        if not self.title_var.get().strip(): return messagebox.showwarning("Validación","El título es obligatorio.")
        due=self.due_var.get().strip(); 
        if due and not validar_fecha(due): return messagebox.showwarning("Validación","Fecha inválida (YYYY-MM-DD).")
        data=(self.title_var.get().strip(),self.desc_text.get("1.0",tk.END).strip(),due or None,self.priority_var.get(),self.status_var.get())
        self.db.update_task(self.task_id,*data) if self.task_id else self.db.add_task(*data)
        self.on_save(); self.destroy()

class AboutWindow(tk.Toplevel):
    def __init__(self,m,db):
        super().__init__(m); self.title("Acerca / Estadísticas"); self.resizable(False,False)
        ttk.Label(self,text="Gestor de Tareas Personales",font=("TkDefaultFont",12,"bold")).pack(pady=8)
        tasks=db.get_all_tasks(); total=len(tasks); comp=sum(1 for t in tasks if t[6]=="Completada")
        for t in [f"Total de tareas: {total}",f"Tareas completadas: {comp}",f"Tareas pendientes: {total-comp}"]: ttk.Label(self,text=t).pack(anchor="w",padx=12)
        ttk.Button(self,text="Cerrar",command=self.destroy).pack(pady=8)

class TaskManagerApp(tk.Tk):
    def __init__(self):
        super().__init__(); self.title("Gestor de Tareas Personales"); self.geometry("950x520"); self.db=TaskDB()
        self.style=ttk.Style(self)
        try: self.style.theme_use("clam")
        except: pass
        self.create_widgets(); self.load_tasks(); self.check_due_alerts()
    def create_widgets(self):
        top=ttk.Frame(self); top.pack(fill="x",padx=8,pady=8)
        ttk.Label(top,text="Buscar:").pack(side="left")
        self.search_var=tk.StringVar(); e=ttk.Entry(top,textvariable=self.search_var,width=30); e.pack(side="left",padx=5); e.bind("<Return>",lambda ev:self.search_tasks())
        for t,text,cmd in [(0,"Ir",self.search_tasks),(1,"Mostrar todo",self.load_tasks),(2,"Agregar",self.open_add),(3,"Editar",self.open_edit),(4,"Eliminar",self.delete_selected),(5,"Marcar Completada",self.mark_completed),(6,"Acerca/Stats",self.open_about)]:
            ttk.Button(top,text=text,command=cmd).pack(side="right",padx=4) if t>1 else ttk.Button(top,text=text,command=cmd).pack(side="left",padx=3)
        cols=("id","title","created","due","priority","status"); headers=["ID","Título","Fecha creación","Vencimiento","Prioridad","Estado"]
        self.tree=ttk.Treeview(self,columns=cols,show="headings")
        for c,h,w in zip(cols,headers,[50,320,150,120,80,100]): self.tree.heading(c,text=h); self.tree.column(c,width=w,anchor="center" if c in ("id","created","due","priority","status") else "w")
        self.tree.pack(fill="both",expand=True,padx=8,pady=(0,8))
        # Configurar colores de tags
        colors = {"completada":"#C8E6C9","alta":"#FFCDD2","media":"#FFF9C4","baja":"#E0E0E0","vencida":"#FF8A80","proxima":"#FFF59D"}
        for tag,color in colors.items(): self.tree.tag_configure(tag,background=color)
        bottom=ttk.Frame(self); bottom.pack(fill="x",padx=8,pady=5); self.info_label=ttk.Label(bottom,text="Seleccione una tarea para ver detalles."); self.info_label.pack(side="left")
        self.tree.bind("<Double-1>",lambda e:self.open_edit())
    def load_tasks(self):
        for r in self.tree.get_children(): self.tree.delete(r)
        rows=self.db.get_all_tasks()
        for r in rows:
            tid,title,desc,created,due,pr,st=r
            tag = "completada" if st=="Completada" else ("alta" if pr=="Alta" else ("media" if pr=="Media" else "baja"))
            # Revisar fechas para alertas
            try:
                if due and st!="Completada":
                    due_dt = datetime.strptime(due,"%Y-%m-%d"); today = datetime.today()
                    tag = "vencida" if due_dt < today else ("proxima" if 0<=(due_dt-today).days<=2 else tag)
            except: pass
            try: created_fmt=datetime.fromisoformat(created).strftime("%Y-%m-%d %H:%M") if created else ""
            except: created_fmt=created or ""
            self.tree.insert("",tk.END,values=(tid,title,created_fmt,due or "",pr or "",st or ""),tags=(tag,))
        self.info_label.config(text=f"Tareas cargadas: {len(rows)}")
    def check_due_alerts(self):
        rows=self.db.get_all_tasks(); vencidas,proximas=[],[]
        for r in rows:
            due=r[4]; st=r[6]; 
            if due and st!="Completada":
                try: due_dt=datetime.strptime(due,"%Y-%m-%d"); today=datetime.today(); diff=(due_dt-today).days
                except: continue
                if diff<0: vencidas.append(r[1])
                elif 0<=diff<=2: proximas.append(r[1])
        if vencidas: msg+=f"Tareas vencidas:\n"+", ".join(vencidas)+"\n"
        if proximas: msg+=f"Tareas próximas a vencer:\n"+", ".join(proximas)
        if msg: messagebox.showwarning("Alertas de vencimiento",msg)
    def search_tasks(self):
        q=self.search_var.get().strip()
        if not q: return self.load_tasks()
        for r in self.tree.get_children(): self.tree.delete(r)
        rows=self.db.search_tasks(q)
        for r in rows:
            tid,title,desc,created,due,pr,st=r
            tag = "completada" if st=="Completada" else ("alta" if pr=="Alta" else ("media" if pr=="Media" else "baja"))
            try:
                if due and st!="Completada":
                    due_dt=datetime.strptime(due,"%Y-%m-%d"); today=datetime.today()
                    tag = "vencida" if due_dt<today else ("proxima" if 0<=(due_dt-today).days<=2 else tag)
            except: pass
            try: created_fmt=datetime.fromisoformat(created).strftime("%Y-%m-%d %H:%M") if created else ""
            except: created_fmt=created or ""
            self.tree.insert("",tk.END,values=(tid,title,created_fmt,due or "",pr or "",st or ""),tags=(tag,))
        self.info_label.config(text=f"Resultados encontrados: {len(rows)}")
    def get_selected_id(self):
        sel=self.tree.selection(); return None if not sel else self.tree.item(sel[0])["values"][0]
    def open_add(self): TaskForm(self,self.db,self.load_tasks)
    def open_edit(self):
        tid=self.get_selected_id(); TaskForm(self,self.db,self.load_tasks,tid) if tid else messagebox.showwarning("Atención","Seleccione una tarea.")
    def delete_selected(self):
        tid=self.get_selected_id(); 
        if tid and messagebox.askyesno("Confirmar","¿Eliminar la tarea seleccionada?"): self.db.delete_task(tid); self.load_tasks(); messagebox.showinfo("Eliminado","Tarea borrada correctamente.")
    def mark_completed(self):
        tid=self.get_selected_id(); 
        if not tid: return
        r=self.db.get_task(tid)
        if not r: return messagebox.showerror("Error","No se encontró la tarea.")
        self.db.update_task(tid,r[1],r[2],r[4],r[5],"Completada"); self.load_tasks(); messagebox.showinfo("Actualizado","Tarea marcada como completada.")
    def open_about(self): AboutWindow(self,self.db)
    def on_close(self): self.db.close(); self.destroy()

def mostrar_bienvenida():
    def ingresar(): splash.destroy(); abrir_gestor()
    splash=tk.Tk(); splash.title("Bienvenido"); splash.geometry("500x300"); splash.configure(bg="#8A2BE2"); splash.resizable(False,False)
    splash.update_idletasks()
    x=(splash.winfo_screenwidth()-500)//2; y=(splash.winfo_screenheight()-300)//2; splash.geometry(f"500x300+{x}+{y}")
    tk.Label(splash,text="Task Manager - Gestor de Tareas Personales",bg="#8A2BE2",fg="white",font=("Helvetica",16,"bold")).pack(pady=(20,10))
    tk.Label(splash,text="¡Hola! Bienvenido al Gestor de Tareas\n\nPequeños avances diarios generan grandes resultados.",bg="#8A2BE2",fg="white",font=("Helvetica",14),wraplength=400).pack(expand=True)
    ttk.Button(splash,text="Ingresar",command=ingresar).pack(pady=20)
    splash.mainloop()

def abrir_gestor():
    app=TaskManagerApp(); app.protocol("WM_DELETE_WINDOW",app.on_close); app.mainloop()

if __name__=="__main__": mostrar_bienvenida()
