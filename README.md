# Smart Device Management System
# MINI OOP PROJECT

## Devices

| Device | Parent/Child | Unique Features |
|--------|-------------|-----------------|
| **SmartDevice** | Parent | `name`, `__device_id`, `__power_status`, `turn_on()`, `turn_off()`, `display_info()` |
| **Light** | Child | `brightness`, `adjust_brightness()`, `show_light()` |
| **TemperatureSensor** | Child | `temperature`, `set_temperature()`, `show_temperature()` |
| **SecurityCamera** | Child | `recording`, `start_recording()`, `stop_recording()`, `show_camera()` |




## How to Run

###  Jupyter Notebook (Recommended)

```bash
jupyter notebook KISSEIH KENNETH DAVID KORLEY MINI OOP PROJECT'.ipynb
```

Run each cell sequentially by pressing `Shift + Enter`.


## Menu Navigation

The program uses a **nested menu system**:

```
========== MAIN MENU ==========
1. Light
2. Temperature Sensor
3. Security Camera
4. Exit
```

Each device has its own sub-menu:
- **Light**: Turn ON/OFF, Adjust Brightness, View Information
- **Temperature Sensor**: Turn ON/OFF, Set Temperature, View Information
- **Security Camera**: Turn ON/OFF, Start/Stop Recording, View Information

## Author
KENNETH  DAVID KORLEY KISSEIH


## License

This project is for academic purposes only.
