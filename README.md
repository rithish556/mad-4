package com.example.electricitybill;

import androidx.appcompat.app.AppCompatActivity;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;
import android.widget.Toast;

public class MainActivity extends AppCompatActivity {

    EditText etUnits;
    Button btnCalculate;
    TextView tvResult;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        etUnits = findViewById(R.id.etUnits);
        btnCalculate = findViewById(R.id.btnCalculate);
        tvResult = findViewById(R.id.tvResult);

        btnCalculate.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {

                String unitsStr = etUnits.getText().toString();

                if (unitsStr.isEmpty()) {
                    Toast.makeText(MainActivity.this,
                            "Please enter units",
                            Toast.LENGTH_SHORT).show();
                    return;
                }

                double units = Double.parseDouble(unitsStr);
                double billAmount = calculateBill(units);

                tvResult.setText("Total Bill: ₹ " + billAmount);
            }
        });
    }

    private double calculateBill(double units) {

        double amount;

        if (units <= 100) {
            amount = units * 1.5;
        } else if (units <= 200) {
            amount = (100 * 1.5) + ((units - 100) * 2.5);
        } else if (units <= 300) {
            amount = (100 * 1.5) + (100 * 2.5) + ((units - 200) * 4);
        } else {
            amount = (100 * 1.5) + (100 * 2.5) + (100 * 4) + ((units - 300) * 6);
        }

        return amount;
    }
}
