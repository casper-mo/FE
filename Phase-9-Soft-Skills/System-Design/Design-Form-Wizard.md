# Design a Multi-Step Form Wizard with Validation

## Requirements

Design a multi-step form that guides users through a complex data entry process — like onboarding, checkout, or application forms.

### Functional Requirements

```markdown
- Multiple steps with clear progress indication
- Per-step validation before advancing
- Navigate forward and backward between steps
- Save progress (survive page refresh)
- Final review step before submission
- Accessible navigation (keyboard, screen reader)
- Conditional steps (show/hide based on previous answers)
```

### Non-Functional Requirements

```markdown
- Responsive on mobile
- Form state persisted to localStorage
- Validation errors shown inline
- Works without JavaScript for basic steps (progressive enhancement)
```

---

## Architecture and Data Flow

```mermaid
graph TD
    subgraph Form Wizard
        A[WizardProvider] --> B[StepIndicator]
        A --> C[StepRouter]
        C --> D[Step 1: Personal Info]
        C --> E[Step 2: Address]
        C --> F[Step 3: Payment]
        C --> G[Step 4: Review]
        A --> H[NavigationButtons]
    end

    subgraph State Management
        I[useReducer] --> J[Form Data]
        I --> K[Current Step]
        I --> L[Step Validity]
        J --> M[localStorage Sync]
    end

    subgraph Validation
        N[Zod Schema per Step] --> O[Validate on Next]
        O --> P[Show Inline Errors]
    end

    A --> I
    H --> O
```

---

## State Management Options

### Option 1: useReducer + Context

Best for most multi-step forms:

```tsx
interface WizardState {
  currentStep: number;
  totalSteps: number;
  data: Record<string, unknown>;
  stepValidity: Record<number, boolean>;
  isSubmitting: boolean;
}

type WizardAction =
  | { type: "NEXT_STEP" }
  | { type: "PREV_STEP" }
  | { type: "GO_TO_STEP"; step: number }
  | { type: "UPDATE_DATA"; data: Record<string, unknown> }
  | { type: "SET_STEP_VALIDITY"; step: number; isValid: boolean }
  | { type: "SET_SUBMITTING"; isSubmitting: boolean };

function wizardReducer(state: WizardState, action: WizardAction): WizardState {
  switch (action.type) {
    case "NEXT_STEP":
      return {
        ...state,
        currentStep: Math.min(state.currentStep + 1, state.totalSteps - 1),
      };
    case "PREV_STEP":
      return {
        ...state,
        currentStep: Math.max(state.currentStep - 1, 0),
      };
    case "GO_TO_STEP":
      return { ...state, currentStep: action.step };
    case "UPDATE_DATA":
      return { ...state, data: { ...state.data, ...action.data } };
    case "SET_STEP_VALIDITY":
      return {
        ...state,
        stepValidity: { ...state.stepValidity, [action.step]: action.isValid },
      };
    case "SET_SUBMITTING":
      return { ...state, isSubmitting: action.isSubmitting };
    default:
      return state;
  }
}
```

### Option 2: URL State

Store the current step in the URL for shareable/bookmarkable forms:

```tsx
// URL: /onboarding?step=2
function useStepFromUrl() {
  const searchParams = useSearchParams();
  const router = useRouter();

  const currentStep = Number(searchParams.get("step") ?? "1");

  const goToStep = (step: number) => {
    const params = new URLSearchParams(searchParams);
    params.set("step", String(step));
    router.push(`?${params.toString()}`);
  };

  return { currentStep, goToStep };
}
```

### Option 3: react-hook-form (Recommended for Complex Forms)

```tsx
import { useForm, FormProvider } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";

interface WizardFormData {
  // Step 1
  firstName: string;
  lastName: string;
  email: string;
  // Step 2
  street: string;
  city: string;
  state: string;
  zipCode: string;
  // Step 3
  cardNumber: string;
  expiryDate: string;
  cvv: string;
}
```

---

## Per-Step Validation with Zod

Define a Zod schema for each step:

```typescript
import { z } from "zod";

const personalInfoSchema = z.object({
  firstName: z.string().min(1, "First name is required"),
  lastName: z.string().min(1, "Last name is required"),
  email: z.string().email("Invalid email address"),
  phone: z.string().regex(/^\+?[\d\s-]{10,}$/, "Invalid phone number"),
});

const addressSchema = z.object({
  street: z.string().min(1, "Street is required"),
  city: z.string().min(1, "City is required"),
  state: z.string().min(2, "State is required"),
  zipCode: z.string().regex(/^\d{5}(-\d{4})?$/, "Invalid ZIP code"),
});

const paymentSchema = z.object({
  cardNumber: z.string().regex(/^\d{16}$/, "Card number must be 16 digits"),
  expiryDate: z.string().regex(/^\d{2}\/\d{2}$/, "Format: MM/YY"),
  cvv: z.string().regex(/^\d{3,4}$/, "CVV must be 3-4 digits"),
});

// Map step index to schema
const stepSchemas = [personalInfoSchema, addressSchema, paymentSchema];
```

> [!tip] Validate only the current step
> Don't validate all steps at once — it confuses users and shows errors for steps they haven't reached.

---

## LocalStorage Persistence

```tsx
const STORAGE_KEY = "wizard_form_data";

function usePersistedWizard() {
  const [state, dispatch] = useReducer(wizardReducer, undefined, () => {
    // Initialize from localStorage
    const saved = localStorage.getItem(STORAGE_KEY);
    if (saved) {
      try {
        return JSON.parse(saved) as WizardState;
      } catch {
        // Corrupted data, start fresh
      }
    }
    return initialState;
  });

  // Save to localStorage on every state change
  useEffect(() => {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
  }, [state]);

  // Clear on successful submission
  const clearSavedData = () => {
    localStorage.removeItem(STORAGE_KEY);
  };

  return { state, dispatch, clearSavedData };
}
```

> [!warning] Don't persist sensitive data
> Never store credit card numbers, passwords, or SSNs in localStorage. Only persist non-sensitive fields.

---

## Progress Indicator

```tsx
interface Step {
  id: number;
  label: string;
  isCompleted: boolean;
  isCurrent: boolean;
}

function StepIndicator({
  steps,
  currentStep,
  onStepClick,
}: StepIndicatorProps) {
  return (
    <nav aria-label="Form progress">
      <ol className="flex items-center justify-between">
        {steps.map((step, index) => (
          <li key={step.id} className="flex items-center">
            <button
              onClick={() => step.isCompleted && onStepClick(index)}
              disabled={!step.isCompleted && !step.isCurrent}
              className={cn(
                "w-10 h-10 rounded-full flex items-center justify-center",
                "text-sm font-semibold transition-colors",
                step.isCompleted && "bg-green-500 text-white cursor-pointer",
                step.isCurrent && "bg-blue-600 text-white ring-4 ring-blue-200",
                !step.isCompleted &&
                  !step.isCurrent &&
                  "bg-gray-200 text-gray-500",
              )}
              aria-current={step.isCurrent ? "step" : undefined}
              aria-label={`Step ${index + 1}: ${step.label}`}
            >
              {step.isCompleted ? "✓" : index + 1}
            </button>
            <span className="ml-2 text-sm font-medium hidden md:inline">
              {step.label}
            </span>
            {index < steps.length - 1 && (
              <div
                className={cn(
                  "h-0.5 w-12 mx-4",
                  step.isCompleted ? "bg-green-500" : "bg-gray-200",
                )}
              />
            )}
          </li>
        ))}
      </ol>
    </nav>
  );
}
```

```mermaid
flowchart LR
    A["① Personal Info<br/>(completed ✓)"] --> B["② Address<br/>(current)"]
    B --> C["③ Payment<br/>(upcoming)"]
    C --> D["④ Review<br/>(upcoming)"]

    style A fill:#22c55e,color:#fff
    style B fill:#3b82f6,color:#fff
    style C fill:#e5e7eb,color:#6b7280
    style D fill:#e5e7eb,color:#6b7280
```

---

## Final Review Step

```tsx
function ReviewStep({ data }: { data: WizardFormData }) {
  return (
    <div className="space-y-6">
      <h2 className="text-2xl font-bold">Review Your Information</h2>

      <ReviewSection
        title="Personal Information"
        editStep={0}
        fields={[
          { label: "Name", value: `${data.firstName} ${data.lastName}` },
          { label: "Email", value: data.email },
          { label: "Phone", value: data.phone },
        ]}
      />

      <ReviewSection
        title="Address"
        editStep={1}
        fields={[
          { label: "Street", value: data.street },
          {
            label: "City",
            value: `${data.city}, ${data.state} ${data.zipCode}`,
          },
        ]}
      />

      <ReviewSection
        title="Payment"
        editStep={2}
        fields={[
          {
            label: "Card",
            value: `•••• •••• •••• ${data.cardNumber.slice(-4)}`,
          },
          { label: "Expires", value: data.expiryDate },
        ]}
      />
    </div>
  );
}

function ReviewSection({ title, editStep, fields }: ReviewSectionProps) {
  const { dispatch } = useWizard();

  return (
    <div className="border rounded-lg p-4">
      <div className="flex justify-between items-center mb-3">
        <h3 className="font-semibold text-lg">{title}</h3>
        <button
          onClick={() => dispatch({ type: "GO_TO_STEP", step: editStep })}
          className="text-blue-600 text-sm hover:underline"
        >
          Edit
        </button>
      </div>
      <dl className="space-y-2">
        {fields.map(({ label, value }) => (
          <div key={label} className="flex">
            <dt className="w-24 text-gray-500">{label}:</dt>
            <dd className="font-medium">{value}</dd>
          </div>
        ))}
      </dl>
    </div>
  );
}
```

---

## Accessible Multi-Step Navigation

```tsx
function NavigationButtons({
  onNext,
  onPrev,
  isFirstStep,
  isLastStep,
  isSubmitting,
}: NavProps) {
  return (
    <div
      className="flex justify-between mt-8"
      role="navigation"
      aria-label="Form navigation"
    >
      <button
        type="button"
        onClick={onPrev}
        disabled={isFirstStep}
        className={cn(
          "px-6 py-2 rounded-lg font-medium",
          isFirstStep ? "invisible" : "border border-gray-300 hover:bg-gray-50",
        )}
        aria-label="Go to previous step"
      >
        ← Back
      </button>

      <button
        type="submit"
        onClick={onNext}
        disabled={isSubmitting}
        className="px-6 py-2 bg-blue-600 text-white rounded-lg font-medium 
                   hover:bg-blue-700 disabled:opacity-50"
        aria-label={isLastStep ? "Submit form" : "Go to next step"}
      >
        {isSubmitting ? "Submitting..." : isLastStep ? "Submit" : "Next →"}
      </button>
    </div>
  );
}
```

> [!note] Accessibility requirements
>
> - Use `aria-current="step"` on the current step indicator
> - Use `aria-label` on navigation buttons
> - Announce step changes to screen readers with live regions
> - Support keyboard navigation (Tab, Enter, Escape)
> - Focus the first field when navigating to a new step

```tsx
// Auto-focus first field on step change
useEffect(() => {
  const firstInput = document.querySelector<HTMLInputElement>(
    `#step-${currentStep} input, #step-${currentStep} select`,
  );
  firstInput?.focus();
}, [currentStep]);
```

---

## Complete Wizard Component

```tsx
function FormWizard() {
  const { state, dispatch, clearSavedData } = usePersistedWizard();
  const { currentStep, data } = state;
  const router = useRouter();

  const steps = [
    { label: "Personal Info", component: PersonalInfoStep },
    { label: "Address", component: AddressStep },
    { label: "Payment", component: PaymentStep },
    { label: "Review", component: ReviewStep },
  ];

  const handleNext = async () => {
    const schema = stepSchemas[currentStep];
    if (schema) {
      const result = schema.safeParse(data);
      if (!result.success) {
        // Show validation errors
        return;
      }
    }
    dispatch({ type: "NEXT_STEP" });
  };

  const handleSubmit = async () => {
    dispatch({ type: "SET_SUBMITTING", isSubmitting: true });
    try {
      await api.post("/api/onboarding", data);
      clearSavedData();
      router.push("/success");
    } catch (error) {
      toast.error("Submission failed. Please try again.");
    } finally {
      dispatch({ type: "SET_SUBMITTING", isSubmitting: false });
    }
  };

  const StepComponent = steps[currentStep].component;

  return (
    <div className="max-w-2xl mx-auto py-8">
      <StepIndicator steps={steps} currentStep={currentStep} />
      <div className="mt-8">
        <StepComponent data={data} dispatch={dispatch} />
      </div>
      <NavigationButtons
        onNext={currentStep === steps.length - 1 ? handleSubmit : handleNext}
        onPrev={() => dispatch({ type: "PREV_STEP" })}
        isFirstStep={currentStep === 0}
        isLastStep={currentStep === steps.length - 1}
        isSubmitting={state.isSubmitting}
      />
    </div>
  );
}
```

---

## Key Takeaways

> [!tip] Form wizard design principles
>
> 1. **Validate per step** — don't overwhelm with all errors at once
> 2. **Persist to localStorage** — users shouldn't lose progress on refresh
> 3. **Clear progress indicator** — show where they are and what's left
> 4. **Review before submit** — let users verify everything
> 5. **Edit from review** — click "Edit" to jump back to any step
> 6. **Focus management** — auto-focus first field on each step
> 7. **Don't persist sensitive data** — no credit cards in localStorage

---

## Further Reading

- [[Design-Component-Library]] — Reusable form components
- [[Design-File-Upload]] — File uploads within form steps
