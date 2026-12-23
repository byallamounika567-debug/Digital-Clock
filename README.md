# Digital-Clock
import tkinter as tk
from time import strftime

# Create Window
root = tk.Tk()
root.title("Digital Clock")
root.geometry("500x250")
root.configure(bg="black")

# Display Heading
heading = tk.Label(
    root,
    text="DIGITAL CLOCK",
    font=("Arial", 20, "bold"),
    bg="black",
    fg="white"
)
heading.pack(pady=15)

# Create Clock Label
clock_label = tk.Label(
    root,
    font=("Arial", 45, "bold"),
    bg="black",
    fg="cyan"
)
clock_label.pack(pady=10)

# Display Date
date_label = tk.Label(
    root,
    font=("Arial", 16),
    bg="black",
    fg="white"
)
date_label.pack()

# Update Time Function
def update_time():
    current_time = strftime("%H:%M:%S %p")
    current_date = strftime("%d-%m-%Y")

    clock_label.config(text=current_time)
    date_label.config(text=current_date)

    root.after(1000, update_time)

# Start Clock
update_time()

root.mainloop()
