# ANDROID STUDIO – ADDITION OF TWO NUMBERS

**Student Name:** Karthik  
**Register Number:** 212225220049
**Application Name:** Addition App  
**Platform:** Android Studio  
**Programming Language:** Java

## 1. AIM

To create an Android application to get two numbers from the user and display their addition result on the next page using Android Studio.

## 2. PROCEDURE

1. Open Android Studio and create a new project.
2. Select Empty Views Activity.
3. Design the first page using two EditText fields and a Calculate button.
4. Create another XML layout named `activity2.xml`.
5. Create a Java class named `ResultActivity`.
6. Get the two input values using EditText.
7. Add the two numbers when the Calculate button is clicked.
8. Pass the result using Intent.
9. Display the answer on the second page using TextView.
10. Run the application in the Android Emulator.

## 3. PROGRAM CODE

### A. activity_main.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <TextView
        android:id="@+id/textView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Addition Problem"
        android:textSize="20sp"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        android:layout_marginTop="64dp"/>

    <EditText
        android:id="@+id/num1"
        android:layout_width="290dp"
        android:layout_height="wrap_content"
        android:hint="Input1"
        android:inputType="numberSigned"
        app:layout_constraintTop_toBottomOf="@id/textView"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        android:layout_marginTop="48dp"/>

    <EditText
        android:id="@+id/num2"
        android:layout_width="290dp"
        android:layout_height="wrap_content"
        android:hint="Input2"
        android:inputType="numberSigned"
        app:layout_constraintTop_toBottomOf="@id/num1"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        android:layout_marginTop="28dp"/>

    <Button
        android:id="@+id/calculate"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Calculate"
        app:layout_constraintTop_toBottomOf="@id/num2"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        android:layout_marginTop="36dp"/>

</androidx.constraintlayout.widget.ConstraintLayout>
```

### B. activity2.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <TextView
        android:id="@+id/result"
        android:layout_width="277dp"
        android:layout_height="wrap_content"
        android:text="The Result"
        android:textSize="24sp"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"/>

</androidx.constraintlayout.widget.ConstraintLayout>
```

### C. MainActivity.java

```java
package com.example.one22;

import android.os.Bundle;
import android.widget.*;
import android.content.Intent;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    EditText num1, num2;
    Button calculate;

    @Override
    protected void onCreate(Bundle b) {
        super.onCreate(b);
        setContentView(R.layout.activity_main);

        num1 = findViewById(R.id.num1);
        num2 = findViewById(R.id.num2);
        calculate = findViewById(R.id.calculate);

        calculate.setOnClickListener(v -> {

            String a = num1.getText().toString().trim();
            String b1 = num2.getText().toString().trim();

            if (a.isEmpty() || b1.isEmpty()) {
                Toast.makeText(this,
                    "Enter both numbers",
                    Toast.LENGTH_SHORT).show();
                return;
            }

            try {
                int n1 = Integer.parseInt(a);
                int n2 = Integer.parseInt(b1);
                int sum = n1 + n2;

                Intent i = new Intent(
                    MainActivity.this,
                    ResultActivity.class
                );

                i.putExtra("answer", sum);
                startActivity(i);

            } catch (NumberFormatException e) {
                Toast.makeText(this,
                    "Invalid Number",
                    Toast.LENGTH_SHORT).show();
            }
        });
    }
}
```

### D. ResultActivity.java

```java
package com.example.one22;

import android.os.Bundle;
import android.widget.TextView;
import androidx.appcompat.app.AppCompatActivity;

public class ResultActivity extends AppCompatActivity {

    TextView result;

    @Override
    protected void onCreate(Bundle b) {
        super.onCreate(b);
        setContentView(R.layout.activity2);

        result = findViewById(R.id.result);

        int answer = getIntent().getIntExtra("answer", 0);

        result.setText("Answer: " + answer);
    }
}
```

### E. AndroidManifest.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:supportsRtl="true"
        android:theme="@style/Theme.One22">

        <activity
            android:name=".ResultActivity"
            android:exported="false" />

        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:windowSoftInputMode="adjustResize">

            <intent-filter>
                <action android:name="android.intent.action.MAIN"/>
                <category android:name="android.intent.category.LAUNCHER"/>
            </intent-filter>

        </activity>

    </application>
</manifest>
```

## 4. SAMPLE INPUT

- First Number: 50
- Second Number: 50

## 5. OUTPUT

**Expected Output:**
<img width="1920" height="1080" alt="Screenshot (208)" src="https://github.com/user-attachments/assets/6b28856b-0f28-4006-a01f-e4cf836b57f2" />

<img width="1920" height="1080" alt="Screenshot (209)" src="https://github.com/user-attachments/assets/faa3b11f-1f57-40b6-b673-b406313e5228" />


Answer: 100

The application displays the calculated result on the second page.

## 6. RESULT

Thus, the Android application for adding two numbers was successfully created using Java and Android Studio. The result is displayed on the next activity using Intent.
