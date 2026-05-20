# Firestore Schema Design

## Collections & Documents

### `users/{userId}`

```typescript
interface UserProfile {
  userId: string;
  email: string;
  displayName: string;
  createdAt: Timestamp;
  lastLoginAt: Timestamp;
  notificationPreferences: {
    pushEnabled: boolean;
    emailEnabled: boolean;
    reminderLeadDays: number; // default: 7
  };
}
```

### `users/{userId}/vehicles/{vehicleId}`

```typescript
interface VehicleProfile {
  // From VIN decode
  vin: string;
  make: string;
  model: string;
  modelYear: number;
  trim?: string;
  engineType?: string;
  driveType?: string;
  fuelType?: string;
  bodyClass?: string;
  manufacturerName?: string;
  
  // User provided
  nickname?: string;
  currentMileage: number;
  licensePlate?: string;
  purchaseDate?: Timestamp;
  
  // Metadata
  createdAt: Timestamp;
  updatedAt: Timestamp;
  vinDecodedAt: Timestamp;
  photoURL?: string;
}
```

### `users/{userId}/vehicles/{vehicleId}/maintenance/{entryId}`

```typescript
interface MaintenanceRecord {
  type: 'oil_change' | 'tire_rotation' | 'brake_service' 
      | 'battery' | 'air_filter' | 'coolant' | 'transmission' 
      | 'timing_belt' | 'spark_plugs' | 'inspection' | 'other';
  description: string;
  dueMileage: number;
  performedMileage?: number;
  dueDate?: Timestamp;
  performedDate?: Timestamp;
  status: 'upcoming' | 'due' | 'overdue' | 'completed';
  notes?: string;
  estimatedCost?: number;
  actualCost?: number;
  reminderSent: boolean;
  createdAt: Timestamp;
  updatedAt: Timestamp;
}
```

### `users/{userId}/vehicles/{vehicleId}/diagnostics/{logId}`

```typescript
interface DiagnosticLog {
  input: {
    type: 'text' | 'warning_light_photo' | 'noise_description';
    content: string;
  };
  vehicleContext: {
    make: string;
    model: string;
    year: number;
    mileage: number;
  };
  aiResponse: string;
  disclaimers: string[];
  createdAt: Timestamp;
}
```

## Indexes

### Composite Indexes Required

| Collection | Fields | Query Pattern |
|-----------|--------|---------------|
| `maintenance` | `status, dueMileage` | Get all overdue maintenance |
| `maintenance` | `vehicleId, status, dueDate` | User's dashboard: upcoming services |
| `diagnostics` | `vehicleId, createdAt` | History view (sorted by date) |
| `vehicles` | `userId, createdAt` | User's garage listing |

## Security Rules

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users can only read/write their own data
    match /users/{userId} {
      allow read, write: if request.auth != null 
        && request.auth.uid == userId;
      
      match /vehicles/{vehicleId} {
        allow read, write: if request.auth != null 
          && request.auth.uid == userId;
        
        match /maintenance/{entryId} {
          allow read, write: if request.auth != null 
            && request.auth.uid == userId;
        }
        
        match /diagnostics/{logId} {
          allow read, write: if request.auth != null 
            && request.auth.uid == userId;
        }
      }
    }
  }
}
```
