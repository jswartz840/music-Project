# music-Project
music info and sorter
import os
import shutil
import tkinter as tk
from tkinter import filedialog, messagebox

def select_file():
    filepath = filedialog.askopenfilename(
        title="Select Target File", 
        filetypes=(("Audio Files", "*.mp3 *.wav *.flac *.m4a"), ("All Files", "*.*"))
    )
    if filepath:
        file_entry.delete(0, tk.END)
        file_entry.insert(0, filepath)

def execute_sort():
    artist = artist_entry.get().strip()
    song = song_entry.get().strip()
    filepath = file_entry.get().strip()

    if not artist or not song or not filepath:
        messagebox.showerror("Execution Error", "All fields require input. Missing parameters.")
        return

    if not os.path.exists(filepath):
        messagebox.showerror("Path Error", "Source file does not exist.")
        return

    # Extract base directory and file extension
    base_dir = os.path.dirname(filepath)
    _, ext = os.path.splitext(filepath)
    
    # Define target architecture
    artist_folder = os.path.join(base_dir, artist)
    new_filename = f"{artist} - {song}{ext}"
    new_filepath = os.path.join(artist_folder, new_filename)
    
    try:
        # Generate directory if it doesn't exist
        if not os.path.exists(artist_folder):
            os.makedirs(artist_folder)
        
        # Move and rename the file
        shutil.move(filepath, new_filepath)
        
        messagebox.showinfo("Operation Successful", f"File routed successfully to:\n{new_filepath}")
        
        # Purge inputs for the next operation
        artist_entry.delete(0, tk.END)
        song_entry.delete(0, tk.END)
        file_entry.delete(0, tk.END)
        
    except Exception as e:
        messagebox.showerror("System Error", f"Unhandled exception during file operation:\n{str(e)}")

# --- GUI Architecture ---
root = tk.Tk()
root.title("Audio Architecture Sorter")
root.geometry("450x250")
root.configure(bg="#000000")
root.resizable(False, False)

# Aesthetics
bg_color = "#000000"
fg_color = "#FF0000"
font_main = ("Courier", 11, "bold")
font_title = ("Courier", 14, "bold")

# Header
title_label = tk.Label(root, text="[ FILE ROUTING PROTOCOL ]", bg=bg_color, fg=fg_color, font=font_title)
title_label.pack(pady=15)

# Input container setup
input_frame = tk.Frame(root, bg=bg_color)
input_frame.pack(fill="x", padx=20)

# File Selection Row
file_btn = tk.Button(input_frame, text="BROWSE", bg=bg_color, fg=fg_color, font=font_main, command=select_file, relief="flat", activebackground=fg_color, activeforeground=bg_color)
file_btn.grid(row=0, column=0, pady=5, sticky="w")
file_entry = tk.Entry(input_frame, bg="#111111", fg=fg_color, font=font_main, insertbackground=fg_color, relief="solid", highlightbackground=fg_color, highlightthickness=1)
file_entry.grid(row=0, column=1, pady=5, padx=(10, 0), sticky="ew")

# Artist Input Row
artist_label = tk.Label(input_frame, text="ARTIST:", bg=bg_color, fg=fg_color, font=font_main)
artist_label.grid(row=1, column=0, pady=5, sticky="w")
artist_entry = tk.Entry(input_frame, bg="#111111", fg=fg_color, font=font_main, insertbackground=fg_color, relief="solid", highlightbackground=fg_color, highlightthickness=1)
artist_entry.grid(row=1, column=1, pady=5, padx=(10, 0), sticky="ew")

# Song Input Row
song_label = tk.Label(input_frame, text="SONG:  ", bg=bg_color, fg=fg_color, font=font_main)
song_label.grid(row=2, column=0, pady=5, sticky="w")
song_entry = tk.Entry(input_frame, bg="#111111", fg=fg_color, font=font_main, insertbackground=fg_color, relief="solid", highlightbackground=fg_color, highlightthickness=1)
song_entry.grid(row=2, column=1, pady=5, padx=(10, 0), sticky="ew")

input_frame.columnconfigure(1, weight=1)

# Execution Button
run_btn = tk.Button(root, text="EXECUTE SORT", bg=bg_color, fg=fg_color, font=font_title, command=execute_sort, relief="flat", activebackground=fg_color, activeforeground=bg_color, highlightbackground=fg_color, highlightthickness=2)
run_btn.pack(pady=20, fill="x", padx=20)

root.mainloop()
