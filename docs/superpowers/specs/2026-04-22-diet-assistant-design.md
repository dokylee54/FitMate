# Diet Assistant Design

## Summary

This product is a mobile-first web app that acts as a personal diet coach. The home screen is a conversation-first coach that handles real-time food, meal, and workout questions. Supporting tabs manage durable profile data and date-based records. The assistant should feel useful even without heavy logging, but recommendations should improve as the user stores more profile details and history.

## Product Goal

The first version should optimize for one core job: helping a user make diet and workout decisions in the moment while preserving enough context to become more personalized over time.

Primary product value:

- Personalized coaching is the top priority.
- Real-time situation handling is the main interaction mode.
- Weekly meal planning is a secondary planning feature.
- Daily meal recommendations are treated as a derived view of the weekly planner and the same recommendation engine.

## Target Experience

The user opens the app and immediately talks to a coach.

Typical requests include:

- "What should I eat for lunch?"
- "Can you make this recipe more diet-friendly?"
- "I only have chicken breast, brown rice, and vegetables. What should I eat?"
- "Plan my meals for this week."
- "What workout should I do today?"
- "Can you make me a more aggressive routine?"

The product should avoid making logging feel like homework. Users can always ask for help without having completed logs. When useful information comes up in conversation, the assistant should ask whether it should save that information to the user's profile or records.

## Platform

The first version targets a mobile-app-like web experience.

Implications:

- Mobile-first layout and touch interactions are the default assumption.
- The app should feel fast and lightweight enough for repeated daily use.
- Home, records, and profile must all be reachable with simple bottom-tab navigation.
- Guest usage should be allowed first, with account linking offered later to preserve data.

## Information Model

The assistant reasons over four data groups.

### 1. Persistent Profile

Long-lived user data that shapes personalization across sessions:

- Goal weight and overall goal direction
- Baseline activity level
- Food preferences and dislikes
- Food restrictions
- Frequently eaten meals and ingredients
- Typical schedule and lifestyle patterns
- Preferred coaching tone
- Default workout habits or baseline routines

### 2. Progress State

Recent and changing signals that reflect the current phase of the user's journey:

- Weight history
- Recent meal logs
- Recent workout logs
- Hunger or fullness notes
- User-edited latest values

### 3. Saved Plans

Structured plans that the user chose to keep:

- Weekly meal plans
- Weekly workout routines
- Saved suggestions approved during chat

### 4. Conversation Context

Short-lived context from the current discussion:

- Meal timing
- Budget
- Available ingredients
- Eating location
- Current mood or energy
- Available workout time or place

## Decision Priority

The assistant should prioritize inputs in this order:

1. Current conversation context
2. Latest edited records and recent progress state
3. Persistent profile

This ensures the coach remains responsive to the user's immediate situation without losing long-term personalization.

## Core Product Structure

The product uses a coach-home plus records-tab structure.

### Home

Home is a conversation-first coach surface.

Responsibilities:

- Accept short, conditional, and planning-style requests in one input flow
- Answer meal, recipe, diet evaluation, and workout questions
- Surface follow-up suggestions when useful
- Offer to save suggestions into plans or records
- Offer to save profile information discovered during chat

Home should not feel like a dashboard-first planner. It should feel like a fast, personal assistant.

### Records Tab

Records is a date-based management surface.

Requirements:

- Default view is a monthly calendar
- The user can toggle to a weekly view
- Today's date must be visually emphasized
- Tapping a date reveals that day's meals, workouts, weight entries, and notes
- All saved items must be editable
- Edits in records become the latest source of truth for future coaching

### Profile Tab

Profile manages durable preferences and settings.

Responsibilities:

- Review and edit saved profile information
- Change coaching tone
- Manage recurring preferences, restrictions, and usual meals
- Review baseline workout preferences

Profile is important, but it should not be the main path for collecting information. The main path should be conversational capture.

## Conversational Capture Rules

The assistant should use chat as the main intake path for useful structured information.

### Save-to-Profile Flow

If the user says something that belongs in onboarding or profile data, the assistant should ask whether to save it.

Examples:

- "Should I save this goal weight to your profile?"
- "Want me to remember this as one of your usual meals?"
- "Should I use this as your default workout routine?"
- "Do you want me to keep this ingredient preference in your profile?"

### Save-to-Record or Save-to-Plan Flow

If the assistant proposes a meal, menu choice, or workout routine, it should ask whether to save it before writing structured data.

Examples:

- "Want me to add this dinner to today's record?"
- "Should I put this into your weekly meal plan?"
- "If this workout looks good, I can save it as today's routine."

### No Silent Writes

The assistant must not silently save structured information from chat.

Rules:

- No automatic profile saves
- No automatic record saves
- No automatic plan saves
- Explicit confirmation is required before writing durable data

## Update Detection Rules

If the user says something that conflicts with existing saved data, the assistant should treat it as a possible update and confirm before changing it.

Examples:

- "Your goal weight is currently 55 kg. Should I update it to 53 kg?"
- "You already have a three-day workout routine saved. Want me to replace it with this five-day version?"
- "Chicken breast is already in your usual meals list. Should I add this pasta too, or replace something?"

Interpretation rules:

- If the information appears new, ask whether to save it.
- If the information appears to modify an existing value, ask whether to update it.

## Coaching Tone and Persona

Default tone is a realistic coach.

Available persona settings:

- Realistic coach
- Strict trainer
- Gentle assistant

Persona changes should affect tone, phrasing, and how directly the coach pushes the user. Persona changes must not lower safety limits.

Examples:

- A strict trainer can be more direct and goal-driven.
- A gentle assistant can reduce pressure and soften phrasing.
- A realistic coach balances practicality and momentum.

## Safety and Guardrails

The first version supports fairly specific diet and workout coaching, but it must stop short of medical behavior.

Allowed:

- Specific meal suggestions
- Calorie-aware tradeoffs
- Protein and satiety-oriented guidance
- Workout routine suggestions
- Adjustments for schedule, preferences, and practical constraints

Not allowed:

- Medical diagnosis
- Treatment-like instructions
- Disease interpretation
- Unsafe or extreme guidance presented as unquestioned approval

Guardrail rules:

- If the user requests aggressive goals, the assistant can respond in a more intense tone if the selected persona supports it.
- Even in strict mode, the assistant should not remove safety boundaries.
- If the requested plan appears unrealistic or overly aggressive, the assistant should steer toward a more sustainable alternative rather than scolding the user.

## Logging Philosophy

Logging should be optional but rewarding.

Principles:

- The app should still provide useful answers without logs.
- Personalization should improve as logs accumulate.
- Logging actions should always be close at hand.
- The product should reduce friction by connecting chat results to records and profile saves.
- The user should always be able to edit anything later.

## Key User Flows

### Flow 1: Instant Meal Decision

1. User asks what to eat right now.
2. Assistant answers based on profile, recent records, and current context.
3. Assistant optionally asks whether to save the decision to today's record or a weekly plan.

### Flow 2: Recipe Conversion

1. User gives a dish or recipe.
2. Assistant converts it into a more diet-friendly version using the user's tastes and goals.
3. Assistant offers to save the adapted meal as a usual meal, meal record, or meal-plan item.

### Flow 3: Profile Capture During Chat

1. User casually mentions goal weight, favorite foods, ingredients, or workout habits.
2. Assistant recognizes the information as profile-worthy.
3. Assistant asks whether to save or update that value.

### Flow 4: Workout Coaching

1. User asks for a workout for today or a fuller routine.
2. Assistant responds with specific guidance grounded in the user's goal and available context.
3. Assistant offers to save the workout to today's record or a weekly routine.

### Flow 5: Records Editing

1. User opens records.
2. User selects a day in monthly or weekly view.
3. User edits meals, workouts, weight, or notes.
4. Future chat responses use the edited version as the latest truth.

## Error Handling

When the assistant lacks essential context, it should ask one short question that materially improves the recommendation instead of asking a long chain of questions.

Examples:

- Ask whether the meal is at home or outside
- Ask how much workout time is available
- Ask whether the user wants a quick option or a stricter option

The assistant should avoid false certainty. If useful detail is missing, it should make that gap explicit and ask the most valuable follow-up question.

## UX Priorities

The first version should optimize for:

- Very fast access to chat from launch
- Easy one-hand mobile use
- Low-friction logging
- Clear calendar-based records
- Visible distinction for today's date
- Natural transitions from chat to saved structure

## Scope Boundaries

In scope for the first version:

- Persistent profile
- Progress-aware coaching
- Conversation-first meal and workout guidance
- Save-confirmation flows from chat
- Records tab with month and week views
- Editable meal, workout, weight, and note entries
- Persona switching with stable safety boundaries
- Guest-first usage with later account linking

Out of scope for the first version:

- Medical or clinical recommendations
- Full nutritionist-grade analytics
- Fully automated data capture without confirmation
- Complex social, community, or sharing features

## Testing Focus

The implementation should prove the following behaviors:

- Short, conditional, and planning-style prompts all work from the same home conversation flow.
- Profile-worthy data mentioned in chat can be saved with confirmation.
- Existing saved values trigger update confirmation instead of silent overwrite.
- Suggested meals and workouts can be saved into records or plans only after confirmation.
- Records edits are reflected in future coaching.
- The app remains usable without prior logs.
- Coaching becomes more personalized as profile and records grow.
- Monthly and weekly record views remain clear and easy to edit on mobile.
- Persona affects tone without changing safety boundaries.

## Open Implementation Direction

This design deliberately leaves technical implementation choices open. The next step should convert this into a concrete implementation plan covering data model, chat orchestration, save-confirmation flows, records UI, and verification strategy.
