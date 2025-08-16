# HealthConnectOnFHIR

An Android library that converts [Health Connect](https://developer.android.com/health-and-fitness/guides/health-connect) data types to [FHIR R4](https://hl7.org/fhir/) Observations with proper LOINC coding.

## Features

- 🔄 Convert Health Connect records to FHIR R4 Observations
- 📊 Support for common health metrics (steps, weight, heart rate, etc.)
- 🏥 Proper LOINC coding for medical interoperability
- ✅ Comprehensive unit tests
- 🚀 Easy integration with existing Android apps

## Supported Health Connect Types

| Health Connect Type | FHIR Observation | LOINC Code | Unit |
|---------------------|------------------|------------|------|
| `StepsRecord` | Number of steps | 55423-8 | steps |
| `WeightRecord` | Body weight | 29463-7 | g |
| `ActiveCaloriesBurnedRecord` | Calories burned | 41981-2 | kcal |
| `BloodPressureRecord` | Blood pressure panel | 85354-9 | mmHg |
| `HeightRecord` | Body height | 8302-2 | m |
| `HeartRateRecord` | Heart rate | 8867-4 | beats/minute |
| `BodyTemperatureRecord` | Body temperature | 8310-5 | °C |

## Installation

### Using JitPack

Add JitPack repository to your project-level `build.gradle` or `settings.gradle`:

```kotlin
dependencyResolutionManagement {
    repositories {
        maven { url = uri("https://jitpack.io") }
    }
}
```

Add the dependency to your app-level `build.gradle`:

```kotlin
dependencies {
    implementation 'com.github.vishnuravi:HealthConnectOnFHIR:1.0.0'
}
```

### Requirements

- Android API level 34+
- Health Connect installed on device
- FHIR R4 library dependency (automatically included)

## Usage

### Basic Conversion

```kotlin
import edu.stanford.healthconnectonfhir.toObservation
import edu.stanford.healthconnectonfhir.toObservations
import androidx.health.connect.client.records.*

// Convert a steps record
val stepsRecord = StepsRecord(
    count = 10000,
    startTime = Instant.now().minus(1, ChronoUnit.HOURS),
    endTime = Instant.now(),
    startZoneOffset = null,
    endZoneOffset = null
)
val observation = stepsRecord.toObservation()

// Convert weight record
val weightRecord = WeightRecord(
    weight = Mass.kilograms(70.0),
    time = Instant.now(),
    zoneOffset = null
)
val weightObservation = weightRecord.toObservation()

// Convert heart rate (returns multiple observations for multiple samples)
val heartRateRecord = HeartRateRecord(
    startTime = Instant.now().minus(1, ChronoUnit.HOURS),
    endTime = Instant.now(),
    samples = listOf(
        HeartRateRecord.Sample(time = Instant.now(), beatsPerMinute = 72)
    ),
    startZoneOffset = null,
    endZoneOffset = null
)
val heartRateObservations = heartRateRecord.toObservations()
```

### Working with Health Connect Client

```kotlin
import androidx.health.connect.client.HealthConnectClient
import androidx.health.connect.client.request.ReadRecordsRequest
import androidx.health.connect.client.time.TimeRangeFilter
import edu.stanford.healthconnectonfhir.toObservation

class HealthDataConverter {
    private val healthConnectClient = HealthConnectClient.getOrCreate(context)
    
    suspend fun convertStepsToFhir(): List<Observation> {
        val request = ReadRecordsRequest(
            recordType = StepsRecord::class,
            timeRangeFilter = TimeRangeFilter.between(
                startTime = Instant.now().minus(7, ChronoUnit.DAYS),
                endTime = Instant.now()
            )
        )
        
        val response = healthConnectClient.readRecords(request)
        return response.records.map { it.toObservation() }
    }
}
```

### Blood Pressure Handling

Blood pressure records create composite observations with systolic and diastolic components:

```kotlin
val bpRecord = BloodPressureRecord(
    time = Instant.now(),
    systolic = Pressure.millimetersOfMercury(120.0),
    diastolic = Pressure.millimetersOfMercury(80.0),
    zoneOffset = null
)

val bpObservation = bpRecord.toObservation()
// Contains two components: systolic (LOINC 8480-6) and diastolic (LOINC 8462-4)
```

## Example Integration

```kotlin
class FhirHealthSync {
    private val healthConnectClient = HealthConnectClient.getOrCreate(context)
    private val fhirClient = // Your FHIR client
    
    suspend fun syncHealthDataToFhir() {
        // Read various health records
        val stepsRecords = healthConnectClient.readRecords(
            ReadRecordsRequest(StepsRecord::class, timeRangeFilter)
        ).records
        
        val weightRecords = healthConnectClient.readRecords(
            ReadRecordsRequest(WeightRecord::class, timeRangeFilter)
        ).records
        
        // Convert to FHIR observations
        val observations = mutableListOf<Observation>()
        observations.addAll(stepsRecords.map { it.toObservation() })
        observations.addAll(weightRecords.map { it.toObservation() })
        
        // Upload to FHIR server
        observations.forEach { observation ->
            fhirClient.create(observation)
        }
    }
}
```

## Permissions

Make sure your app has the necessary Health Connect permissions in `AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.health.READ_STEPS" />
<uses-permission android:name="android.permission.health.READ_WEIGHT" />
<uses-permission android:name="android.permission.health.READ_HEART_RATE" />
<!-- Add other permissions as needed -->
```

## Testing

The library includes comprehensive unit tests. Run them with:

```bash
./gradlew test
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Submit a pull request

## License

[Add your license here]

## FHIR Compliance

This library generates FHIR R4 compliant Observations with:
- Proper LOINC coding system references
- Correct observation status (FINAL)
- Appropriate units of measure
- Valid time periods and timestamps

All generated observations follow the [FHIR Observation resource specification](https://hl7.org/fhir/observation.html).