# Temperature-and-Humidity-Monitoring-System
To develop an Android application to monitor temperature and humidity values and display warning messages based on predefined limits.

# TEMPERATURE AND HUMIDITY MONITORING SYSTEM

## 1. AIM
To develop an Android application for monitoring temperature and humidity levels, displaying the measured values, and generating alerts when the readings exceed predefined threshold limits.

## 2. SOFTWARE REQUIREMENTS
- Android Studio
- Java Programming Language
- XML for UI Design
- Android SDK
- Android Emulator or Android Smartphone

**Hardware Requirements (Optional):**
- Raspberry Pi
- DHT11 or DHT22 Temperature and Humidity Sensor
- Wi-Fi connectivity
- Jumper wires and breadboard

## 3. THEORY
A Temperature and Humidity Monitoring System is designed to measure and monitor the surrounding environmental conditions.

Temperature indicates the degree of hotness or coldness of the environment, while humidity represents the amount of water vapour present in the air.

The Android application provides a user-friendly interface to enter or receive temperature and humidity readings and display them on the mobile screen.

The application compares the readings with predefined threshold values and displays warning messages whenever the measured values exceed the specified limits.

A DHT11 or DHT22 sensor can be interfaced with a Raspberry Pi to obtain real-time temperature and humidity readings. The Raspberry Pi can transmit the sensor data to the Android application through Wi-Fi communication.

## 4. PROCEDURE
1. Open Android Studio and create a new project.
2. Select an Empty Views Activity and choose Java as the programming language.
3. Provide the application name as **Temperature and Humidity Monitoring System**.
4. Design the user interface using XML.
5. Add input fields to enter temperature and humidity values.
6. Add a Monitor button to process the entered readings.
7. Add TextViews to display the temperature, humidity and monitoring status.
8. Write Java code to retrieve the entered values.
9. Compare the readings with predefined threshold values.
10. Display suitable warning messages if the readings exceed the limits.
11. Run the application using an Android emulator or smartphone.
12. Verify the application by entering different temperature and humidity values.

## 5. ALGORITHM
1. Start the application.
2. Initialize the temperature and humidity input fields.
3. Enter the temperature and humidity readings.
4. Click the Monitor button.
5. Read the entered values.
6. Check whether the temperature exceeds the predefined limit (35°C).
7. Check whether the humidity exceeds the predefined limit (70%).
8. If either value exceeds its limit, display a warning message.
9. Otherwise, display a normal environmental condition message.
10. Display the readings on the application screen.
11. Stop.
## PROGRAM

### activity_main.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="24dp"
    android:background="#FFFFFF">

    <TextView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="TEMPERATURE AND HUMIDITY MONITOR"
        android:textSize="22sp"
        android:textStyle="bold"
        android:textColor="#000000"
        android:gravity="center"
        android:padding="20dp"/>

    <EditText
        android:id="@+id/etTemperature"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Enter Temperature"
        android:textColor="#000000"
        android:textColorHint="#666666"
        android:inputType="numberDecimal|numberSigned"/>

    <EditText
        android:id="@+id/etHumidity"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Enter Humidity"
        android:textColor="#000000"
        android:textColorHint="#666666"
        android:inputType="numberDecimal"/>

    <Button
        android:id="@+id/btnCheck"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="20dp"
        android:backgroundTint="#6750A4"
        android:textColor="#FFFFFF"
        android:text="CHECK READINGS"/>

    <TextView
        android:id="@+id/tvTemperature"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Temperature: -- °C"
        android:textColor="#000000"
        android:textSize="20sp"
        android:padding="15dp"/>

    <TextView
        android:id="@+id/tvHumidity"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Humidity: -- %"
        android:textColor="#000000"
        android:textSize="20sp"
        android:padding="15dp"/>

    <TextView
        android:id="@+id/tvStatus"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="System Status: Waiting for input"
        android:textColor="#000000"
        android:textSize="18sp"
        android:textStyle="bold"
        android:gravity="center"
        android:padding="15dp"/>

</LinearLayout>
```

### MainActivity.java

```java
package com.example.oopsexp6;

import android.app.Activity;
import android.os.Bundle;
import android.graphics.Color;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;
import android.widget.Toast;

public class MainActivity extends Activity {

    EditText etTemperature, etHumidity;
    Button btnCheck;
    TextView tvTemperature, tvHumidity, tvStatus;

    @Override
    protected void onCreate(Bundle savedInstanceState) {

        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        etTemperature = findViewById(R.id.etTemperature);
        etHumidity = findViewById(R.id.etHumidity);

        btnCheck = findViewById(R.id.btnCheck);

        tvTemperature = findViewById(R.id.tvTemperature);
        tvHumidity = findViewById(R.id.tvHumidity);
        tvStatus = findViewById(R.id.tvStatus);

        btnCheck.setOnClickListener(v -> checkReadings());
    }

    void checkReadings() {

        String t = etTemperature.getText().toString().trim();
        String h = etHumidity.getText().toString().trim();

        if (t.isEmpty() || h.isEmpty()) {

            Toast.makeText(this, "Enter both readings",
                    Toast.LENGTH_SHORT).show();
            return;
        }

        try {

            double temperature = Double.parseDouble(t);
            double humidity = Double.parseDouble(h);

            if (temperature < -50 || temperature > 100 ||
                    humidity < 0 || humidity > 100) {

                Toast.makeText(this, "Invalid sensor readings",
                        Toast.LENGTH_SHORT).show();
                return;
            }

            tvTemperature.setText(
                    "Temperature: " + temperature + " °C");

            tvHumidity.setText(
                    "Humidity: " + humidity + " %");

            if (temperature > 35 || humidity > 70) {

                tvStatus.setText(
                        "WARNING: High Temperature or Humidity!");

                tvStatus.setTextColor(Color.RED);

            } else {

                tvStatus.setText("System Status: NORMAL");

                tvStatus.setTextColor(
                        Color.parseColor("#008000"));
            }

        } catch (NumberFormatException e) {

            Toast.makeText(this, "Invalid input",
                    Toast.LENGTH_SHORT).show();
        }
    }
}
```

## 6. EXPECTED OUTPUT
<img width="959" height="539" alt="image" src="https://github.com/user-attachments/assets/a8ed16c4-75cb-422d-8358-c2cd49eb93ce" />


## 7. APPLICATION FEATURES
- User-friendly Android interface.
- Displays temperature and humidity readings.
- Compares readings with predefined threshold values.
- Generates warning messages for abnormal conditions.
- Supports manual entry of sensor readings.
- Can be extended for real-time monitoring using Raspberry Pi and DHT11/DHT22 sensors.
- Can be enhanced with graphical representation and periodic data logging.

## 8. RESULT
The Temperature and Humidity Monitoring System Android application was developed successfully. The application accepts temperature and humidity readings, displays the values and generates alerts when the readings exceed the predefined threshold limits.

## 9. CONCLUSION
The developed application provides a simple method for monitoring environmental temperature and humidity conditions. It demonstrates Android application development using Java and XML. The system can be further enhanced by interfacing a DHT11/DHT22 sensor with Raspberry Pi to enable real-time environmental monitoring through wireless communication.
