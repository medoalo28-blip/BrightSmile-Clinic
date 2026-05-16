# Remove Dental Chart from the Application

Goal: completely remove the "Dental Chart / خريطة الأسنان" feature from every place in the app. The clinic's brand name "Black & Gold Dental Clinic" stays unchanged — only the dental chart feature is removed.

## What will be removed

1. **Patient profile tab**
   - `src/components/patients/PatientProfile.tsx`: remove the `DentalChart` import, the "خريطة الأسنان / Dental Chart" `TabsTrigger`, its `TabsContent`, and switch the default tab to `appointments`.

2. **Sidebar / Dashboard quick actions**
   - `src/pages/Dashboard.tsx`: remove the `dentalChart` quick-action item and remove it from the `DEFAULT_QA` list (replace with another existing action so the grid stays balanced).
   - `src/components/layout/AppLayout.tsx`: remove the `DentalChartPage` import and the `case 'dental-chart'` route.

3. **Standalone page**
   - Delete `src/pages/DentalChartPage.tsx`.

4. **Dental chart components and assets**
   - Delete the entire `src/components/dental/` folder: `DentalChart.tsx`, `DrawingCanvas.tsx`, `ToothSVG.tsx`, `ToothFrontalSVG.tsx`, `TreatmentModal.tsx`.
   - Delete the chart image asset `src/assets/dental-chart-fdi.png` (and the frontal variant if present).

5. **Translations**
   - `src/contexts/LanguageContext.tsx`: remove the `dentalChart` translation key.

6. **Storage / backup / sync**
   - `src/lib/backup.ts`, `src/lib/syncClient.ts`, `src/pages/SettingsPage.tsx`: remove `'dentalChart'` and `'dental_charts'` keys from the storage-key arrays so the chart data is no longer backed up, synced, or wiped as a separate item.

## What will NOT change

- The clinic's brand text "Black & Gold Dental Clinic", "Dental & Aesthetic Center", lab labels (`dental_labs`, "Dental Tools", معامل الأسنان), and the `Dental Implant` treatment in the registry — these are unrelated to the chart feature.
- All other patient features (appointments, invoices, prescriptions, photos, case sheet) remain.

## Technical notes

- After removing the tab, `defaultValue` on the patient profile `Tabs` becomes `"appointments"`.
- `Stethoscope` icon import in `PatientProfile.tsx` is removed if no longer used.
- No database migrations are needed (data is in `localStorage`); existing `dentalChart` localStorage entries on user devices become orphaned and harmless.
