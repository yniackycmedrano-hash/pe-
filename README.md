# Yniacky\\#
# Add task with priority and deadline
task-cli add "Finish research" --priority high --due 2027-01-05

# Assign category
task-cli add "Study Mathematics" --category school

# Change priority
task-cli priority 1 urgent

# Set deadline
task-cli deadline 1 2027-01-05

# Search tasks
task-cli search "research"

# Filter by category
task-cli list --category school

# Sort tasks
task-cli list --sort priority

# View productivity statistics
task-cli stats

# View overdue tasks
task-cli list overdue

# Export tasks
task-cli export csv
